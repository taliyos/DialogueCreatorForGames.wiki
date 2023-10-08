# About UI Widgets

Dialogue Creator for Games utilizes QT Forms (not QML) to generate/display its UI. Split into "widgets", a widget determines some custom UI. For example, the editor tools bar is composed of a single widget that contains the styling, buttons, and layout. Since that bar is currently using standard QPushButtons, no custom widgets are used within. For an example of custom widgets being used within widgets, check out the Designer.

# Editor Widgets

Editor widgets are widgets used in the main editor.

## Editor Tools
This widget contains the available actions. Each section is separated by a vertical line.

### Button Types
Currently, all buttons are utilizing a single type, the default QPushButton. These buttons are styled to give it a 5px border radius and a gray color.
