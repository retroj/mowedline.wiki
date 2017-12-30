Since Mowedline's configuration is a scheme program, it provides great flexibility in customization of existing widget types and defining new types of widgets entirely. In this section of the manual, we provide examples of custom widgets that may be defined in your .mowedline.

## Audio

### ALSA Volume Level Indicator

To monitor the volume level with ALSA, we spawn `alsactl monitor` and watch its output for events (like volume change or mute state change). On such events, we do a crude parse of `amixer sget Master,0` to retrieve the volume level and mute state. Then we use a formatter to make a simple volume indicator.

```
(use matchable
     regex
     utf8
     utf8-srfi-13)
```

```
;; volume
;;

(define (alsa-volume-get-volume)
  (let loop ((lines (with-input-from-pipe
                     "amixer sget Master,0"
                     read-lines)))
    (if (null? lines)
        #f
        (let ((m (string-match
                  '(: (* any) "[" ($ (+ num)) "%] ["
                      ($ (+ alpha)) "]")
                  (first lines))))
          (if m
              (list (string->number (second m))
                    (if (equal? "off" (third m)) #f #t))
              (loop (rest lines)))))))

(define alsa-volume-format
  (match-lambda
    (#f "")
    ((? string? text) text)
    ((level #f) '(color (1 0 0 1) "MUTE"))
    ((level #t)
     (let* ((indicator "▁▂▄▆█")
            (indicator-length (string-length indicator))
            (n (inexact->exact (floor (* (min 100 level) 0.01 indicator-length)))))
       `(color (0.5 0.5 1 1)
               (font "DejaVu Sans Mono-8:bold"
                     ,(string-pad-right (substring indicator 0 n) indicator-length))
               ,(->string level))))))

(define (widget:alsa-volume)
  (widget:text
   format: alsa-volume-format
   init: (lambda (widget)
           (thread-start!
            (lambda ()
              (call-with-input-pipe
               "stdbuf -oL alsactl monitor"
               (lambda (port)
                 (let ((fileno (port->fileno port)))
                   (let loop ()
                     (thread-wait-for-i/o! fileno input:)
                     (read-line port)
                     (update widget (alsa-volume-get-volume))
                     (loop)))))))
           (update widget (alsa-volume-get-volume)))))
```

## Clipboard / Selection
### GPaste

This is the beginning of a widget that receives updates from the GPaste clipboard manager.

```
(define (widget:gpaste)
  (widget:text
   init: (lambda (widget)
           (let ((ctx (dbus:make-context service: 'org.gnome.GPaste
                                         interface: 'org.gnome.GPaste1
                                         path: "/org/gnome/GPaste")))
             (dbus:register-signal-handler
              ctx "Update"
              (lambda (type replace id)
                (update widget "Text copied!")
                (thread-start! (make-thread (lambda ()
                                              (thread-sleep! 3)
                                              (update widget ""))))))))))
```

### Pure Xlib Selection Tracking

Here is an example of how to do selection tracking without need for a clipboard manager.  In this example, we define a text widget that will be filled with the first two characters from the WM_CLASS (or title, if that property is not set) of the window that owns the selection of your choice, along with some FontAwesome decoration.  Two may be used to show both the PRIMARY and CLIPBOARD selection owners.  It requires the chicken egg `xfixes` and version 1.1.0 or higher of `xlib-utils`.  I have put some effort into making the formatting easy to customize.  It is kind of a complex widget, so we are considering how we might better support this use case in upstream Mowedline.

Import requirements:

```
(use (only data-structures o)
     matchable
     xfixes
     (prefix xlib-utils xu:))
```

Define a text widget that will receive Xfixes selection-notify events, and store the window id of the selection owner.

```
;; selection tracker
;;
(define (widget:selection-tracker selection . args)
  (apply
   widget:text
   init: (lambda (widget)
           (xu:with-xcontext (slot-value (slot-value widget %window:) %xcontext:)
                             (display window xcontext)
             (let* ((event-base (first (xfixes-query-extension display)))
                    (event-type (+ event-base XFIXESSELECTIONNOTIFY))
                    (selection-atom (xinternatom display selection 0)))
               (define (update-selection-owner xcontext event)
                 (let ((owner (xfixesselectionnotifyevent-owner event)))
                   (update widget owner)))
               (xu:add-event-handler! xcontext event-type 0
                                      update-selection-owner
                                      (lambda (event) ;; guard
                                        (= (xfixesselectionnotifyevent-selection event)
                                           selection-atom)))
               (xfixes-select-selection-input
                display window selection-atom
                (bitwise-ior XFIXESSETSELECTIONOWNERNOTIFYMASK
                             XFIXESSELECTIONWINDOWDESTROYNOTIFYMASK
                             XFIXESSELECTIONCLIENTCLOSENOTIFYMASK))
               (update widget (xgetselectionowner display selection-atom)))))
   args))
```

Define a formatter that will query the WM_CLASS of the selection owner's top level window.

```
(define (selection-tracker-format owner)
  (cond
   ((string? owner) owner) ;; handle initialization with empty string
   ((zero? owner) #f)
   (else
    (xu:with-xcontext (current-xcontext) (display)
      (let* ((owner-top (xu:window-find-top-level* display owner))
             (name/class (xu:window-get-class* display owner-top)))
        (match name/class
          (#f (or (xu:window-get-title* display owner-top) "unknown"))
          ((#f #f) (or (xu:window-get-title* display owner-top) "unknown"))
          ((name #f) name)
          ((name class) class)))))))
```

Use it in your widget list like this, with more formatters to colorize it and add decorations.

```
(widget:selection-tracker
 "PRIMARY"
 format: (o (lambda (str)
              `(color (0.4 0.4 0.4) " ("
                      (color (0.9 0.6 0.2) (font "FontAwesome-10" ""))
                      (color (0.45 0.45 0.45) ,str)))
            (lambda (str) (string-take str (min (string-length str) 2)))
            (lambda (str) (or str "-"))
            selection-tracker-format))
(widget:selection-tracker
 "CLIPBOARD"
 format: (o (lambda (str)
              `(color (0.4 0.4 0.4) ","
                      (color (0.9 0.2 0.9) (font "FontAwesome-10" ""))
                      (color (0.45 0.45 0.45) ,str) ")"))
            (lambda (str) (string-take str (min (string-length str) 2)))
            (lambda (str) (or str "-"))
            selection-tracker-format))
```

## Network

### Network Manager

Here is a text widget that receives information about Network Manager connections over DBus, and displays icons with FontAwesome to represent the connection state.

```
(use (prefix dbus dbus:))

;; Network Manager
;;
(define (network-manager-state->symbol state)
  (or (alist-ref
       state
       '((10 . asleep)
         (20 . disconnected)
         (30 . disconnecting)
         (40 . connecting)
         (50 . connected-local)
         (60 . connected-site)
         (70 . connected-global)))
      'unknown))

(define (widget:network-manager-status)
  (widget:text
   font: "FontAwesome-10"
   format: (lambda (state)
             (if (symbol? state)
                 (case state
                   ((unknown) "")
                   ((disconnecting) "")
                   ((disconnected) "")
                   ((connecting) "")
                   ((connected-local connected-site) "")
                   ((connected-global) '(color "#5476a8" "")))
                 state))
   init: (lambda (widget)
           (let ((context (dbus:make-context
                           bus: dbus:system-bus
                           service: 'org.freedesktop.NetworkManager
                           interface: 'org.freedesktop.NetworkManager
                           path: '/org/freedesktop/NetworkManager)))
             (dbus:register-signal-handler
              context 'StateChanged
              (lambda (state) (update widget (network-manager-state->symbol state))))
             (update widget (network-manager-state->symbol
                             (first (dbus:call context "state"))))))))
```

## Power
### Battery

Here is a widget that reads the battery information the `/sys/` filesystem and shows FontAwesome icons to represent level and plugged-in status.  The exact file paths from which the widget reads the information will need to be customized for your system.  Status is updated on a 5 minute interval.

```
;; Battery
;;
(define (clamp x low high)
  (max low (min high x)))

(define (source:sys)
  (list
   (/ (clamp (with-input-from-file
                 "/sys/class/power_supply/BAT0/capacity"
               read)
             0 100)
      100.0)
   (with-input-from-file
       "/sys/class/power_supply/BAT0/status"
     read)))

(define (widget:battery)
  (widget:text
   font: "FontAwesome-10"
   format:
   (match-lambda
    ((capacity status)
     (text-maybe-pad-left ;;XXX: fontawesome's space is narrow
      (list
       (list-ref
        '((color "#a85454" "")
          (color "#a88654" "")
          (color "#8d995c" "")
          (color "#65a854" "")
          (color "#5476a8" ""))
        (inexact->exact
         (round (* 4 capacity))))
       (if (eq? 'Charging status) "" ""))))
    (val val))
   init: (lambda (widget)
           (widget-update-at-interval widget 300 source:sys))))
```

### Battery Charging

This is a non-polling widget that shows when the machine is plugged in.

```
(dbus:auto-unbox-variants #t)
(define (widget:charging)
  (widget:text
   font: "FontAwesome-10"
   init: (lambda (widget)
           (let ((context (dbus:make-context
                           bus: dbus:system-bus
                           service: 'org.freedesktop.UPower
                           interface: 'org.freedesktop.DBus.Properties
                           path: '/org/freedesktop/UPower)))
             (define (do-update status)
               (update widget (if status "" "")))
             (dbus:register-signal-handler
              context 'PropertiesChanged
              (match-lambda*
               (("org.freedesktop.UPower" #(("OnBattery" . status)) _)
                (do-update status))
               (_ #t)))
             (apply do-update (dbus:call context "Get"
                                         "org.freedesktop.UPower"
                                         "OnBattery"))))))
```
