This donation box appeals on every page of the site. It can be edited at any time. Here’s what it looks like:

![](https://dl.dropboxusercontent.com/u/105285/THIS/this.org-wiki-img/widget-donate-intro.png)

The donation appeal is a widget, and can be accessed through the Widget Editor.

## Accessing the Widget editor

There are two ways to navigate to the Widget editor:

1. From the Wordpress dashboard, navigate to __Appearance > Widgets__
2. [Click this link.](http://this.org/wp-admin/widgets.php)

## Editing the text of the donation appeal

On the Widget editor page, click __Donation Appeal__, then the _text_ widget. This opens the widget for editing. It looks similar to this (though the text might change from time to time!)

![](https://dl.dropboxusercontent.com/u/105285/THIS/this.org-wiki-img/widget-donate-edit.png)

You can see how the parts of the widget editor correspond to the donation appeal. There are three basic parts.

1. The __Title__. This is the bold text at the top of the box.
2. The text of the donation appeal
3. A button to drive people to the donation page.

The widget contains some fairly simple HTML. I suggest editing the text and leaving the HTML code as-is. In the screenshot I've highlighted the parts to leave untouched. But everything inside the HTML tags is easily editable without much trouble. Change it as often as you like!

Remember to hit the blue __Save__ button, otherwise the changes will not be saved!

## If you run into trouble

If, after editing the donation appeal text, it stops working or is displaying strangely, you can always revert to the original code. You can just copy-and-paste it from here:

```html
<p class="Widget-donate-text">Independent journalism like this needs your support. Make your tax-deductible donation today!</p>

<a class="Widget-donate-link" href="/donate/">Donate Now</a>
```