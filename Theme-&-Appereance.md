In this page of the customizer (Appereance -> Customize in wordpress backend), you can customize the base colors of your theme.

The most color customization happens with the **'background', 'foreground', 'primary' and 'complementary'** colors. The remaining ones are the ones you can use when specifying a color for other layout elements in [Bulma](https://bulma.io) which is the CSS framework that powers Esky-Theme. For example, you could add a button and attach ```is-<colorname>``` class on it to display it with a ```<colorname>``` background. To do that, add a new block and select 'Edit as HTML':

![Edit as HTML](https://github.com/eskilop/project-addons/raw/master/esky-theme/tutorial/theme_appereance/addinghtml.png)

Type the following code:

```
<a href="/" class="button is-blue">
This is a button
</a>
```

You will obtain:

![button with is-blue class](https://github.com/eskilop/project-addons/raw/master/esky-theme/buttonis.png)

## Notes

* ```<colorname>``` must be one of the following: 'background', 'foreground', 'primary', 'complementary', 'red', 'green', 'orange', 'blue', 'yellow', 'purple', 'lightblue', 'cyan', 'pink'.
* Within the customizer interface, no check whatsoever is made on the fact that a color must respect its given name: you can edit 'Yellow' and assign "#000000" to it with no problem (although interface elements that were intended to be yellow, will now be black.)