# Bootstrap Switch Checkbox
http://www.bootstrap-switch.org/

  Usage:

  With a **= check_box_tag** 
  * you must add the class _switch_checkbox_ and
  * set as **model** variable the name of the model (as it will be used in the link, eg. _events_)
  * set as **attribute** variable the name of the **attribute** you want to change (eg. _is_highlight_)

Eg. the following code produces a switch checkbox for event model and changes the attribute _require_registration_

= check_box_tag @conference.short_title, event.id, event.require_registration, model: 'events', attribute: 'require_registration', class: 'switch-checkbox',
            data: { size: 'small',
                    off_color: 'warning',
                    on_text: 'Yes',
                    off_text: 'No' }

Which will look like this, when require_registration is true:

![switch-checkbox-on](http://paste.opensuse.org/view/raw/55815246)

And like this when require_registration is false:

![switch-checkbox-off](http://paste.opensuse.org/view/raw/63262306)
