As with all function files in your javascript application file reference to any of the geff js files required - **ensuring that it is after reference to jquery**:

```js
//= require geff/alerts
```

After this make sure you include reference to the function in your `public.js` file in a document ready function.

```js
$('#alerts').alerts();
```

The alerts functionality is basic, but it expands on top of the core rails functionality. The are two main functions. 

1. After an period of time the alert will go away. The default of this time is set to 5 seconds. If you want to change it you can pass in a variable into the alerts function in your public.js, for example to have a 1 second alert you can do this: `$('#alerts').alerts(1000);`. If you do not want the alert to ever be hidden, simply pass in 0, like this: `$('#alerts').alerts(0);`
2. The alert will be hidden if the user clicks on an element with the ID `#alert_close`.

All of the alerts code is based on the Rails alerts and flash messages ids and classes, and gives a basic style for these. However the further functionality is based on an adapted version of the `alerts.haml.html` so either grab it from a previous project or make sure this code is in your alerts file (or some variant of this):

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