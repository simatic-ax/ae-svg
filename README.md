# Application example: Tank SVG

## Description

This application example demonstrates how to add and use a custom Scalable Vector Graphics (SVG) asset in a Unified Elements project.
The example features a dynamic Tank graphic that responds to process tags by changing its fill level and displaying status icons based on runtime data.

## Scalable Vector Graphics (SVG)

SVG is a vector-based file format for displaying two-dimensional graphics, diagrams, or illustrations. SVG stores image data as mathematical descriptions of curves, lines, and shapes, which the runtime renders. This is SVG's main advantage: it scales without losing quality. SVGs also reduce the number of HMI elements on a screen, which minimizes render time and increases efficiency. An SVG is static and does not react to runtime data on its own.

Siemens uses SVGHMI, a file type in the Siemens Unified portfolio, for SVG graphics that require dynamic HMI behavior. An `.svghmi` file contains the graphic together with HMI-specific bindings that allow it to react to runtime data. These bindings can connect process values to properties of the graphic.

For static graphics that do not require tag-driven behavior, a standard `.svg` file can be used directly. For dynamic widgets, an `.svghmi` file is used instead. Therefore, both file types are not required for the same graphic: use `.svg` for a static SVG or `.svghmi` for a dynamic HMI graphic.

![SVG definition](docs/img/SVG-definition.png)

## Prerequisites

- The general prerequisites for using SIMATIC AX WinCC Unified Elements apply.
- GitHub account and access token
- A compatible SIMATIC WinCC Unified engineering and runtime environment.

## Installation

1. **Clone the repository**:

   ```bash
   git clone https://github.com/simatic-ax/ae-svg.git
   cd ae-svg
   ```

2. **Install dependencies**:

   ```bash
   apax install
   ```

3. **Open in AX Code** (VS Code with SIMATIC AX extension):

   ```bash
   axcode .
   ```

AX Code starts with the content of the application example.

## Files required for a dynamic SVG

To use an SVG as a dynamic HMI component, an ``.svghmi`` file is used together with the corresponding widget and rendering template definitions. A separate ``.svg`` file is not required for the dynamic widget.

The actual file names may vary depending on the graphic or project:

  * ``.svghmi`` (e.g., TankAnimation.svghmi): Contains the graphic and the HMI-specific bindings and parameters required for dynamic runtime behavior.
  * ``CustomWidgetTypes.type.yml``: Defines the interface of the dynamic SVG component, including properties such as Value, Icon, and EnableAnimation.
  * ``RenderingTemplates.hmi.yml``: Links the custom widget type to the corresponding ``.svghmi`` file.
  
If only a static, non-dynamic graphic is required, a standard .svg file can be used instead of an ``.svghmi`` file.

When reusing the dynamic widget in another project, include the ``.svghmi``, ``CustomWidgetTypes.type.yml``, and ``RenderingTemplates.hmi.yml`` files. The original .svg file is not required for the dynamic widget.

### How to integrate a dynamic SVG into your project?

1. Add the ``.svghmi`` file containing the dynamic graphic to the ``Configuration`` folder. The original ``.svg`` file can also be included as the source graphic or reference file.
2. Create ``RenderingTemplates.hmi.yml`` and define the SVG template in it as follows:

```yaml title="RenderingTemplates.hmi.yml"
RenderingTemplates:
  tank:
    ObjectType: RenderingTemplate
    TemplateFile: ./TankAnimation.svghmi
```

3. Create ``CustomWidgetTypes.type.yml`` and define the SVG or SVGHMI ``CustomWidgetType`` in it as follows:

```yaml title="CustomWidgetTypes.type.yml"
# Version: 2.0

CustomWidgetTypes:
  tanksvg:
    ObjectType: CustomWidgetType
    RenderingTemplate: tank
    PropertyInterface:
      Properties:
        ObjectType: CustomPropertyCollectionType
        DataType:  Enum
        Members:
          Value:
            ObjectType: CustomPropertyType
            DataType: Int
            MinValue: 0
            MaxValue: 100
          Icon:
            ObjectType: CustomEnumPropertyType
            DefaultValue: 0
            EnumValues:
              - NoIcon
              - InfoIcon
              - WarningIcon
```

The ``RenderingTemplates.hmi.yml`` file connects the ``CustomWidgetType`` to the corresponding ``.svghmi`` file. The ``CustomWidgetTypes.type.yml`` file defines the properties exposed by the component, which can then be configured or connected to tags when the widget is instantiated on a screen.

4. Finally, instantiate the dynamic SVG component in the corresponding screen file, for example `Home.screen.hmi.yml`:

```yaml title="Home.screen.hmi.yml"
# Version: 2.0

Screens:
  Home:
    Width: 800
    Height: 600
    BackColor: 0xFF3E435A
    [...]
    Layers:
      Layers_1:
        Items:
          TankSVG:
            ObjectType: CustomWidgetContainer
            ContainedType: tanksvg
            Top: 226
            Left: 42
            Width: 144
            Height: 305
            Dynamics:
              Dynamics_1:
                ObjectType: TagDynamic
                Tag: MyTankLevel
                Direction: biDirectional
                Property: .Properties.Value#Value
              ExprDynamic_1:
                ObjectType: ExpressionDynamic
                Tags:
                - MyTankLevel
                Property: .Properties.Icon#Value
                ValueConverter: '@local::CalculatedIcon'
```
The ``ContainedType`` references the ``tanksvg`` custom widget type, while the defined ``dynamics`` connect its exposed properties to runtime data.

## Features

### Dynamic fill level

The tank uses a ``CalculatedFillHeight`` local definition to map a 0-100% value to the actual pixel height of the SVG rectangle.

![SVG Tank](docs/img/svg-tank.png)

### Status icons

The widget includes an ``Icon`` enum property. Depending on its value (0: NoIcon, 1: Info, 2: Warning), the widget displays the corresponding SVG group. It also includes a ``CalculatedIcon`` value converter that switches icons automatically when the fill level exceeds 85% or is between 30% and 85%.

<img src="docs/img/status0-icon.png" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="docs/img/status1-icon.png" width="200"> &nbsp;&nbsp;&nbsp;&nbsp; <img src="docs/img/status2-icon.png" width="200">

### Animation control

The ``TankAnimation.svghmi`` file includes a Boolean ``EnableAnimation`` parameter. Setting it to true triggers the animations within the SVG graphic.

### Alarms

Configure the ``MyTankLevel`` tag with two AnalogAlarms:

  * LowOutOfRange: Triggers when the level reaches the lower limit.
  * HighOutOfRange: Triggers when the level reaches the upper limit.

![SVG Alarm](docs/img/svg-alarm.png)

## Application login

Use the following login for this application example:

```text
User: Admin
Password: siemens
```

Finally, This is how your screen may look afterwards:
![ae-svg](docs/img/final-ae-svg.png)
