# Component Design
https://medium.com/@lewisplushumphreys/how-were-using-component-based-design-5f9e3176babb

## The Parts that makeup Component Design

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

File and folder naming should ideally be a single word and be clear of its function. e.g. `responsive/desktop.scss` not `base/desktop_styles.scss`

Names of files can be umbrella names for what is typically within them. For example, within the `elements` folder, the file `forms` holds elements typically found within a form, such as `input`, `legend`, `fieldset`, etc

### base/
* import
* mixin
* variables

### identity/
* import
* iconography
* typography
* variables

### elements/
* import
* buttons
* forms
* general
* lists
* media

### components/
* import
* cards
* general
* header
* footer
* hero
* profile

### composition/
* import
* section
* collection
* single
* header
* footer
* general

### layouts/
* import
* grid
* layout

### pages/
* landing
* login
* contact

### responsive/
* **identity**
	* import
* **elements**
	* import
* **components**
	* import 
* **composition**
	* import
* **layouts**
	* import
* **pages**
	* import


### assets/iconography/
* **color**
	* cat.svg
	* hamster.svg
* **white**
	* cat.svg
	* hamster.svg
* **black**
	* cat.svg
	* hamster.svg