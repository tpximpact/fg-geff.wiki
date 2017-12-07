All of the alerts code are based on the Rails alerts and flash messages ids and classes, and gives a basic style for these. However it is based on an adapted version of the `alerts.haml.html` so either grab it from a previous project or make sure this code is in your alerts file:

```haml
- flash.each do |name, msg|
  - next unless msg.is_a?(String) && msg.present?
  #alerts
    .container
      .full_width
        = content_tag :div, msg, :id => "flash_#{name}"
        #alert_close
          =fa_icon "times"
```

This allows both the correct styles and the 'x' for getting rid of the alert message. In order for this to work you will have to have installed GEFF correctly including the JavaScript file for alerts - check out the readme for GEFF for info on this.

```scss
.alert, #alerts {
  background-color: $medium-gray;
  color: $white;

  .container {
    padding-top: 15px;
    padding-bottom: 15px;
  }

  #flash_alert, #flash_notice, #flash_success, #flash_error {
    float: left;
  }
  #alert_close {
    float: right;

    &:hover {
      cursor: pointer;
    }
  }

  &.alert-alert, &.alert-error {
    background-color: $negative-color;
  }
  &.alert-success {
    background-color: $positive-color;
  }
  &.alert-notice {
    background-color: rgba($primary-color, 0.25);
    color: rgba($black, 0.75);
  }
}
```