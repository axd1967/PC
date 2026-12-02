# vendor branching audit

For fun, I audited an old project and it contains several copy-pasta.

For some imports, it would have been difficult to find out where code came from, and what was changed locally.

See also 

- https://github.com/axd1967/vendor-branching

---

## Dump:

```
.
├── ./External
│   ├── ./External/gpengine

```

- https://github.com/manast/cpp-gpengine
- at first sight, two releases, no vendor changes.

local modifs:

- f0a88d211df755d23bb90aa53c93acaa5f9f3d16 : small changes
- 14c79221d4282980b36d7fd63af9e64eca6b4724 : initial vendor drop

```
│   ├── ./External/Micropather

```

- https://github.com/leethomason/MicroPather
- bb4ffca7918d95ebce4eb68dbc7f64e1226d8c28 : vendor drop (I didn't check if anything was locally modified)
- 397edc19f4b1c425b8138a5bf71d62f29e10b292 : Qt 5.2. from vendor? looks probable. local changes? difficult to find out wiothout vendor branches ;-)
- c3491eaae8bb50a528febf4024e02db84f1dd7df : smal change

```
│   ├── ./External/QCustomPlot
│   │   ├── ./External/QCustomPlot/changelog.txt

```

- Copy is 1.1.1; vendor has meanwhile moved to 2.1.1
- https://www.qcustomplot.com/release/2.1.1/changelog.txt
- https://github.com/zohannn/qcustomplot

```
│   ├── ./External/qtpropertybrowser

```

- Many forks exist that are no doubt more recent than Neobo's copy: 
- https://github.com/abhijitkundu/QtPropertyBrowser

```
│   └── ./External/RoBoIO

```

- Neobot: RobIO v1.81
- Vendor is meanwhile v1.9
- https://github.com/roboard/RoBoIO
- It is sometimes difficult to find back where the code came from ...

```
├── ./Qt
│   ├── ./Qt/Apps
│   │   ├── ./Qt/Apps/Apps.pro
│   │   ├── ./Qt/Apps/AX12Playground

```

- https://docs.robotis.com/docs/dxl/model_reference/ax_series/ax-12a/ ?
- Could not find back the source code. This is the typical result of not documenting where source code came from.

```
│   │   ├── ./Qt/Apps/GridEditor
?
│   │   ├── ./Qt/Apps/NClient
?
│   │   ├── ./Qt/Apps/NHexClient
│   │   ├── ./Qt/Apps/NPlayer
│   │   └── ./Qt/Apps/NServer

```

Not sure if these are imported:

```
│   ├── ./Qt/Libraries
│   │   ├── ./Qt/Libraries/CommLib
│   │   ├── ./Qt/Libraries/GraphicStrategy
│   │   ├── ./Qt/Libraries/GridEditorLib
│   │   ├── ./Qt/Libraries/Libraries.pro
│   │   ├── ./Qt/Libraries/ToolsLib
│   │   └── ./Qt/Libraries/WidgetToolsLib
```

