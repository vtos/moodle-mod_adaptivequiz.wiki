Starting from version 2.5.0 (at the moment, for Moodle 4.4 and 4.5 only), attempt feedback can be edited using the Moodle's text editor. In previous versions of the plugin, the feedback text could be edited with just a plain textarea field. This page will help you to disclose all the rich capabilities the new feedback editor gives you.

### Enabling the custom feedback

To enable the custom feedback in the new version, you need to expand the 'Attempt feedback' field set and check 'Enable custom attempt feedback' in the instance form. Unless you do that, the feedback editor field is disabled. This also means no custom feedback is enabled for the instance, and the default text will be used when displaying the attempt finish page to a test-taker.

If you want to disable the custom feedback text for some reason, you need to uncheck 'Enable custom attempt feedback' and save the instance. The feedback text itself will be preserved however, so you could get back to using it later. While keeping the checkbox unchecked, the default text will be displayed to test-takers when finishing an attempt, even if the editor's content is not empty.

### Using the editor

The editor is configured the same way as the description field's one. This means files (images, for example) are supported too. However, you're expected to keep the feedback's text within the common sense, as what you put there will be displayed to test-takers as it is.

### Using the placeholders with attempt results

Apart from the editor's formatting capabilities, you may use such thing as placeholders to insert some parameters right into the custom feedback text. Let's have an example of what a placeholder can do.

Assume you composed the following feedback text:

```
Congratulations! You've finished the test!
Your score is {{abilitymeasure}}, score bound is from {{qlowestlevel}} to {{qhighestlevel}}.
```

Given your instance is configured with the following parameters for questions difficulty in the form:
- lowest level of difficulty: 1
- highest level of difficulty: 100

and on attempt finish the test-taker's ability measure is 78.6, the test-taker will be presented with the following feedback text:

```
Congratulations! You've finished the test!
Your score is 78.6, score bound is from 1 to 100.
```

#### How to insert placeholders in the feedback text

Below the editor field, you can find the 'Available placeholders' dropdown. The dropdown is supplied with a help text to explain its purpose. When unfolding the dropdown, a list of available placeholders is presented. This is the only placeholders you can use in your feedback text. As this is an experimental feature, the list of available parameters is limited. It can be extended in future versions if there's any need for it.

Each available placeholder comes with a short description. The placeholders themselves are displayed **the way they must be put into the editor - enclosed with double curly braces**. Luckily, there's a tool which will help you to put a placeholder into the editor's text with no risk of mistakes. Note the clipboard icon to the right of each placeholder's description. When clicked, the placeholder will be put into the clipboard, and you can then navigate to the editor's text, and paste it there, either using Ctrl + V, or the right mouse button's context menu. When editing the feedback text with placeholders, be careful to not accidentally delete any of placeholders' curly braces - in that case, they won't be recognised as placeholders when outputting the text to test-takers! Always ensure each placeholder to be enclosed by double curly braces and its contents is exactly as written in the available placeholders dropdown.

Placeholders can be formatted as any other text in the editor. For example, you can make it bold, etc.

### Old style ability measure widget

The ability measure widget from the previous version is still there and now is controlled by the 'Show ability measure to students on the feedback page' setting in the instance form. You can use it when you don't want to use any placeholders in your custom feedback text, but still want to present test-takers with their score on attempt finish. In that case, a test-taker will see you custom feedback text and the score widget will be displayed below. Please note, the old-style score widget does not care whether you've already included score data into the feedback text itself using placeholders. If it's set to 'on', it'll be always displayed below the custom feedback text on attempt finish. So, don't forget to tune it with 'Show ability measure to students on the feedback page' set to 'on' or 'off'.