# Diagram type presets

When the student asks for one of these types, use its shapes, styles and layout. These presets set the **structure** (e.g. ER tables use `shape=table;childLayout=tableLayout`). A style preset from `shapes-and-styles.md` then layers colour, font and arrow style on top.

## Flowchart

| Element | Style | Notes |
| --- | --- | --- |
| Start/End | `ellipse;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;` | Green oval |
| Process | `rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;` | Blue rectangle |
| Decision | `rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;` | Yellow diamond |
| Input/Output | `shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;` | Orange parallelogram |
| Subprocess | `shape=process;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;` | Purple, double side borders |
| Yes/No labels | `value="Yes"` / `value="No"` on decision arrows | Always label decision branches |
| Layout | TB, 200 px vertical gap | Decisions branch left/right, then merge back to the centre |

## Cross-functional flowchart (swimlanes)

A flowchart split by **who does what**: one lane per person, role, group or system.

| Element | Style | Notes |
| --- | --- | --- |
| Pool (the process) | `swimlane;html=1;childLayout=stackLayout;horizontal=1;startSize=30;horizontalStack=0;resizeParent=1;resizeParentMax=0;collapsible=0;` | Outer container, label = process name |
| Lane (role) | `swimlane;html=1;startSize=30;horizontal=0;collapsible=0;fillColor=none;` | Child of the pool, one per role |
| Steps | Flowchart styles above | `parent` = the lane id; coordinates relative to the lane |
| Hand-off arrow | `edgeStyle=orthogonalEdgeStyle;html=1;rounded=1;` | Arrows crossing lanes are the hand-offs, the point of the diagram |
| Layout | LR inside horizontal lanes, time flows left to right | Each step stays in its actor's lane; at least 160 px between steps |

## Architecture / system diagram

| Element | Style | Notes |
| --- | --- | --- |
| Layer/tier | `swimlane;startSize=30;` | Containers: e.g. Client / Server / Data |
| Component | `rounded=1;whiteSpace=wrap;html=1;` + tier colour | Colour by tier |
| Database | `shape=cylinder3;whiteSpace=wrap;html=1;` | Green |
| Queue/bus/hub | `rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;` | Yellow, placed centrally |
| Gateway | `rounded=1;` with orange | Orange |
| External system | `rounded=1;dashed=1;fillColor=#f5f5f5;strokeColor=#666666;` | Dashed border = outside your control |
| Layout | TB or LR by number of tiers; 4+ tiers → TB | Hub nodes centred |

Good prompts list every component, state each relation with a verb and protocol ("the app sends readings over Bluetooth"), and say what is external.

## ML / deep learning model figure

| Element | Style | Notes |
| --- | --- | --- |
| Layer block | `rounded=1;whiteSpace=wrap;html=1;` + type colour | Main building block |
| Input/Output | `fillColor=#d5e8d4;strokeColor=#82b366;` | Green |
| Convolution / pooling | `fillColor=#dae8fc;strokeColor=#6c8ebf;` | Blue |
| Attention / Transformer | `fillColor=#e1d5e7;strokeColor=#9673a6;` | Purple |
| RNN / LSTM / GRU | `fillColor=#fff2cc;strokeColor=#d6b656;` | Yellow |
| Fully connected / linear | `fillColor=#ffe6cc;strokeColor=#d79b00;` | Orange |
| Loss / activation | `fillColor=#f8cecc;strokeColor=#b85450;` | Red/pink |
| Skip connection | `dashed=1;endArrow=block;curved=1;` | Dashed curved arrow |
| Tensor shape label | `value="Conv2D&#xa;(B, 64, 32, 32)"` | Shape as second line |
| Layout | TB (data flows top to bottom), layers 150 px apart | Group encoder/decoder as swimlanes |

Annotate each layer with its tensor shape (the size of the data array) as `(B, C, H, W)` (batch, channels, height, width) or `(B, T, D)` (batch, time steps, features). Shape labels are what make the figure teachable.

## UML class diagram

| Element | Style | Notes |
| --- | --- | --- |
| Class box | `swimlane;fontStyle=1;align=center;startSize=26;html=1;` | 3 sections: name / attributes / methods |
| Separator | `line;strokeWidth=1;fillColor=none;align=left;verticalAlign=middle;spacingTop=-1;spacingLeft=3;spacingRight=10;rotatable=0;labelPosition=left;points=[];portConstraint=eastwest;` | Between sections |
| Inheritance | `endArrow=block;endFill=0;` | Hollow triangle |
| Implementation | `endArrow=block;endFill=0;dashed=1;` | Dashed + hollow triangle |
| Composition | `endArrow=diamondThin;endFill=1;` | Filled diamond (part cannot exist without the whole) |
| Aggregation | `endArrow=diamondThin;endFill=0;` | Hollow diamond |
| Layout | TB, classes 250 px apart | Interfaces above implementations; show multiplicities (`1`, `0..1`, `1..*`) as end labels |

## Sequence diagram

| Element | Style | Notes |
| --- | --- | --- |
| Actor/object | `shape=umlLifeline;perimeter=lifelinePerimeter;whiteSpace=wrap;html=1;container=1;collapsible=0;recursiveResize=0;outlineConnect=0;portConstraint=eastwest;` | Lifeline with dashed vertical line |
| Sync message | `html=1;verticalAlign=bottom;endArrow=block;` | Solid, filled head |
| Async message | `html=1;verticalAlign=bottom;endArrow=open;dashed=1;` | Dashed, open head |
| Return | `html=1;verticalAlign=bottom;endArrow=open;dashed=1;strokeColor=#999999;` | Grey dashed |
| Activation bar | narrow rectangle (10 px wide) as a child of the lifeline | Shows when an object is busy |
| Layout | lifelines 200 px apart; time flows top to bottom | Messages 40–50 px apart vertically |

Compute coordinates systematically: lifeline i at x = 40 + 200·i; message k at y = 80 + 45·k; each message arrow runs between the two lifelines' centre x at its y (use waypoint-free straight edges with `edgeStyle=none`, or source/target points). Show failure paths when asked; they are what people tend to leave out.

## ER diagram (database tables)

| Element | Style | Notes |
| --- | --- | --- |
| Table | `shape=table;startSize=30;container=1;collapsible=1;childLayout=tableLayout;fixedRows=1;rowLines=0;fontStyle=1;strokeColor=#6c8ebf;fillColor=#dae8fc;` | Each table is a container |
| Row (column) | `shape=tableRow;horizontal=0;startSize=0;swimlaneHead=0;swimlaneBody=0;fillColor=none;collapsible=0;dropTarget=0;points=[[0,0.5],[1,0.5]];portConstraint=eastwest;fontSize=12;` | Child of the table |
| Primary key | `fontStyle=1` on the row, `PK` prefix | |
| Foreign key link | `dashed=1;endArrow=ERmandOne;startArrow=ERmandOne;` (or `ERmany`, `ERoneToMany`) | Crow's-foot notation |
| Layout | TB, tables 300 px apart | Related tables near each other |

From pasted SQL: one table per `CREATE TABLE`, one row per column, mark `PRIMARY KEY` and `REFERENCES`/`FOREIGN KEY` columns, and draw one crow's-foot link per foreign key.

## C4 model (context / container / component)

| Element | Style | Notes |
| --- | --- | --- |
| Person | `shape=mxgraph.c4.person2;html=1;whiteSpace=wrap;fontColor=#ffffff;fillColor=#083F75;strokeColor=#06315C;` | 200×180 |
| Software system | `rounded=1;arcSize=10;html=1;whiteSpace=wrap;fontColor=#ffffff;fillColor=#1061B0;strokeColor=#0D5091;` | 240×120 |
| External system | same, `fillColor=#8C8496;strokeColor=#736782;` | Grey |
| Container | same, `fillColor=#23A2D9;strokeColor=#0E7DAD;` | Mid-blue |
| Component | same, `fillColor=#63BEF2;strokeColor=#2086C9;` | Light blue |
| Database | `shape=cylinder3;size=15;boundedLbl=1;` + container colours | |
| Relationship | `endArrow=blockThin;endFill=1;html=1;fontSize=11;fontColor=#404040;strokeColor=#828282;labelBackgroundColor=#ffffff;` | Label = action/protocol |
| Label | `Name&#xa;[Type: Tech]&#xa;description` | Standard 3-line C4 label |
| Drill-down | wrap the cell in `<UserObject id="…" label="…" link="data:page/id,PAGEID">` | Click jumps to the child page |
| Layout | TB, one `<diagram>` page per level | |

## BPMN (business process)

| Element | Style | Notes |
| --- | --- | --- |
| Pool / Lane | as in the cross-functional flowchart | One lane per role |
| Task | `shape=mxgraph.bpmn.task2;whiteSpace=wrap;rectStyle=rounded;size=10;html=1;container=1;expand=0;collapsible=0;taskMarker=abstract;` | `taskMarker=user`, `service`, `manual`, `send`, `receive` |
| Start event | `shape=mxgraph.bpmn.event;html=1;perimeter=ellipsePerimeter;aspect=fixed;outline=standard;symbol=general;verticalLabelPosition=bottom;verticalAlign=top;align=center;labelBackgroundColor=#ffffff;` 50×50 | `symbol=message` or `timer` |
| Intermediate event | same, `outline=throwing` or `outline=catching` | Double circle |
| End event | same, `outline=end;symbol=general` | Thick circle |
| Gateway | `shape=mxgraph.bpmn.gateway2;html=1;perimeter=rhombusPerimeter;outline=none;symbol=none;gwType=exclusive;verticalLabelPosition=bottom;verticalAlign=top;align=center;labelBackgroundColor=#ffffff;` 50×50 | `gwType=exclusive`, `parallel`, `inclusive` |
| Sequence flow | `edgeStyle=elbowEdgeStyle;html=1;endArrow=blockThin;endFill=1;` | Solid |
| Message flow | `dashed=1;dashPattern=8 4;endArrow=blockThin;endFill=1;startArrow=oval;startFill=0;startSize=4;endSize=6;html=1;` | Only **between** pools |
| Data object | `shape=mxgraph.bpmn.data2;size=15;html=1;verticalLabelPosition=bottom;verticalAlign=top;align=center;` 40×60 | |
| Layout | LR inside lanes; events and gateways centred on the flow line | Sequence flows never cross pool borders |

## Network topology

Shared prefix for every device: `fontColor=#0066CC;verticalAlign=top;verticalLabelPosition=bottom;labelPosition=center;align=center;html=1;outlineConnect=0;fillColor=#CCCCCC;strokeColor=#6881B3;gradientColor=none;strokeWidth=2;`

| Element | Append | Size |
| --- | --- | --- |
| Router | `shape=mxgraph.networks.router;` | 100×30 |
| Switch | `shape=mxgraph.networks.switch;` | 100×30 |
| Firewall | `shape=mxgraph.networks.firewall;` | 100×100 |
| Server | `shape=mxgraph.networks.server;` | 90×100 |
| PC / laptop | `shape=mxgraph.networks.pc;` / `shape=mxgraph.networks.laptop;` | 100×70 / 100×55 |
| Wireless access point | `shape=mxgraph.networks.wireless_hub;` | 100×100 |
| Internet | `shape=mxgraph.networks.cloud;fontColor=#ffffff;` | 90×50 |
| Zone (subnet) | `rounded=1;dashed=1;fillColor=#f5f5f5;strokeColor=#666666;verticalAlign=top;fontStyle=1;container=1;` | Container |
| Cable | `html=1;endArrow=none;strokeWidth=2;` | Label with port or address |
| Wireless / VPN link | `html=1;endArrow=none;dashed=1;` | |
| Layout | TB: internet → router/firewall → switch → devices | |

## SysML (engineering models), short form

- Block: `swimlane;fontStyle=1;align=center;startSize=40;html=1;`, label `&#171;block&#187;&#xa;Name` (the `&#171;` `&#187;` entities draw « »).
- Requirement: `swimlane;fontStyle=1;align=center;startSize=26;html=1;`, label `&#171;requirement&#187;&#xa;Name`, body `id="R1"&#xa;text="…"`.
- Composition: `html=1;endArrow=none;startArrow=diamondThin;startFill=1;` (filled diamond at the owner).
- Generalization: `edgeStyle=none;html=1;endArrow=block;endFill=0;endSize=12;`.
- satisfy / verify / refine: `html=1;endArrow=open;endSize=12;dashed=1;` with label `&#171;satisfy&#187;`.
- Constraint block: `rounded=1;whiteSpace=wrap;html=1;`, label `&#171;constraint&#187;&#xa;{F = m · a}`; binding connectors `html=1;endArrow=none;`.

## Metro-map style (process or journey as a subway map)

Each "line" is a coloured path (`endArrow=none;strokeWidth=6;strokeColor=<line colour>;`), stations are small white circles (`ellipse;aspect=fixed;fillColor=#ffffff;strokeWidth=3;` 20×20), interchanges are larger circles where lines meet. Keep every segment horizontal, vertical or at 45°; if two stations are not aligned, use one bend: the diagonal for the shorter distance, then straight.
