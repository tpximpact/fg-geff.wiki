# Component Design
https://medium.com/@lewisplushumphreys/how-were-using-component-based-design-5f9e3176babb

## The Parts that make up Component Design

### Identity
Typefaces, typography, primary and secondary colours

### Elements
The project’s smallest reusable parts, e.g. buttons, links, inputs, drop-downs etc.

### Components
A Component can be anything that uses at least a few Elements, e.g. cards, heroes and navigation menus

### Compositions
A Composition is a part that has multiple Components inside it. Compositions define how to Components inside it should behave, e.g. surrounding whitespace, titles, looping

### Layouts
Collection of abstract design principles, e.g amount of whitespace, grids, wrappers, column usage, again across all mobile platforms.

### Pages
The arrangement of Composition and components. Herein lies weird page-level exceptions e.g. blue background colour, unique header design.

## Naming of core files and folders

File and folder naming should ideally be a single word and be clear of its function. e.g. `reponsive/deskstop.scss` not `base/desktop_styles.scss`

Names of files can be umbrella names for what is typically within them. For example, within the `elements` folder, the file `forms` holds elements typically found within a form, such as `input`, `legend`, `fieldset`, etc

### Noteworthy

It might be tempting to share naming of files between folders `components` and `composition`. For example, the composition `card` could easily include outer padding or margins to aid its position on the screen. I would advise against using naming in this way and would suggest a more general naming be used within composition such as `section`, `wrapper` or perhaps more specific naming of that composition such as `large`, `wide` or `tight`. Composition should be doing just that, composing components, not being part of them.

### Reusability

It becomes apparent how suitable your code, files and folders have been structured, when switching from project to project.

One of the first mistakes I made, was not ensuring an easy way to locate files and code needed to reassemble a component. Say for example I wish to use a profile card I created previously in another project, locating the component `profile` is easy enough, but the specific elements it uses, becomes less clear without following some simple rules.

If we look at a selection of files that could make up a typical profile card, we can see the `composition` and `components` include pretty clear files. We have `section` for our general compositional choices surrounding a component, and `profile` being the actual component.

As we go into the elements things become a little more general, e.g. `image`, `lists`, `buttons` etc. These files will obviously include many blocks of code related to many other components than just our profile card.

### Typical folder and file structure
```
composition/
	_section.scss
```

```
components/
	_profile.scss
```

```
elements/
	_image.scss
	_lists.scss
	_buttons.scss
	_stats.scss
	_social.scss
	_icons.scss
```

In order to keep code reusable, I have found wrapping code in a class that is defined to the component. In this case `.profile`

### Profile card code example
```
In elements/_image.scss:

.profile {
	.image {
		// unique styling
	}
}
```

```
In elements/_lists.scss:

.profile {
	.lists {
		// unique styling
	}
}
```

```
In elements/_buttons.scss:

.profile {
	.button {
		// unique styling
	}
}
```

```
In elements/_social.scss

.profile {
	.facebook {
		// unique styling
	}
	.twitter {
		// unique styling
	}
}
```

Using **find** in our IDE, we can quickly locate all the elements attached to our component and easily know which files to include in our new project. Using the same file and then simply removing all the unused code, helps keep file naming consistent across each project.


## Suggestive naming

```
base/
	_import.scss
	_general.scss
	_reset.scss
	_animation.scss
	_mixin.scss
	_variables.scss
```
	

```
components/
	_import.scss
	_cards.scss
	_header.scss
	_footer.scss
	_hero.scss
	_profile.scss
```

```
composition/
	_import.scss
	_section.scss
	_collection.scss
	_single.scss
	_header.scss
	_footer.scss
```

```
identity/
	_import.scss
	_iconography.scss
	_typography.scss
	_variables.scss
```

```
elements/
	_import.scss
	_buttons.scss
	_forms.scss
	_lists.scss
	_media.scss
```

```
layouts/
	_import.scss
	_grid.scss
	_layout.scss
```

```
pages/
	_landing.scss
	_login.scss
	_contact.scss
```
	
```
responsive/
	identity/
		_import.scss
	elements/
		_import.scss
	components/
		_import.scss
	composition/
		_import.scss
	layouts/
		_import.scss
	pages/
		_import.scss
```

```
assets/iconography/
	color/
	  _cat.svg
	  _hamster.svg
	white/
	  _cat.svg
	  _hamster.svg
	black/
	  _cat.svg
	  _hamster.svg
```