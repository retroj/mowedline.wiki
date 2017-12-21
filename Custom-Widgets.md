Since Mowedline's configuration is a scheme program, it provides great flexibility in customization of existing widget types and defining new types of widgets entirely. In this section of the manual, we provide examples of custom widgets that may be defined in your .mowedline.

## Battery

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

## Battery Charging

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

## Network Manager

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
