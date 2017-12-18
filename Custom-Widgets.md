Since Mowedline's configuration is a scheme program, it provides great flexibility in customization of existing widget types and defining new types of widgets entirely. In this section of the manual, we provide examples of custom widgets that may be defined in your .mowedline.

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
