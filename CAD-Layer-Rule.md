# Sammy's CAD Layer Rule — Hand Sketch to CAD Drawing

Set by Sammy Wu on 2027-01-01, from his uploaded file `cad_layer.docx`.

**Standing rule:** Whenever Sammy gives Muse a hand sketch (photo/scan with
marked dimensions) and asks for a CAD drawing back, the drawing **must follow
this layer standard exactly** — the 254 layers in his uploaded file, with the
exact layer names, ACI colours, linetypes and lineweights as listed. No
renaming, no "corrected" spelling, no invented layers.

## Source of truth

- Original upload: `workspace/user/files/cad_layer.docx`
- Parsed layer table: `Sammy-CAD-Layers.csv` (254 layers)
- Ready template (all 254 layers, mm): `Sammy-CAD-Layer-Template.dxf`
- AutoCAD script to create/update the layers in an existing drawing:
  `Sammy-CAD-Layers.scr` (run with the `SCRIPT` command)

Every new drawing starts from the template DXF so the layer table is
identical, then geometry is drawn onto the correct layers.

## Drawing rules

1. **Units/scale:** millimetres, model space drawn 1:1 at real size.
   Dimensions on the sketch are real dimensions.
2. **Exact names:** layer names are used character-for-character as in the
   file, including spaces, underscores and original spellings
   (e.g. `141 Tunels`, `664 Escalatrs`). Never rename or tidy them.
3. **ByLayer:** every entity takes colour, linetype and lineweight
   **ByLayer**. No entity-level overrides unless Sammy asks.
4. **No geometry on layer `0`** (except inside blocks) and nothing on
   `Defpoints` except dimension definition points.
5. **Xref layers `000`–`009`** (`000 Xsite`, `001 Xgrid`, `002 Xcolumn`,
   `003 Xplan-lower`, `004 Xplan-upper`, `005 Xplan-typ`, `006 Xelev_sec`,
   `007 Xframing`, `008 Xservice`, `009 Xother`) are for xref/underlay
   reference only — new geometry does not go on them unless Sammy says so.
6. **No invented layers.** If a sketch element has no obvious layer, use the
   closest existing layer and list it in the delivery note for Sammy to
   confirm; if the choice changes meaning (e.g. wall material), ask first.
7. **Area-colour layers** (`C-…`, `C30…C254`, `AGC 082xx`, `08310`) are used
   only for area/colour diagrams, and only with the code Sammy specifies —
   never guess an area code.
8. **Verify before delivery:** reopen the finished DXF, check the layer
   table against the template (name/colour/linetype/lineweight) and list
   which layers were actually used in the delivery message.
9. **Deliver:** DXF (DWG as well if conversion is available) + PDF preview
   for checking, with any assumed dimensions/materials stated plainly.

## Default element-to-layer mapping

Used when the sketch does not say otherwise. Sammy can override any line.

| Element | Layer |
|---|---|
| Site / underlay reference | `000 Xsite` |
| Site boundary | `914 Boundary` |
| Grid lines (horizontal / vertical) | `025-Grid-H` / `025-Grid-V` |
| Grid bubbles / marks | `027-Grid Mark` |
| Grid dimensions | `030 Grid Dim` |
| Dimensions (general) | `031 Dimension` |
| Levels | `032 Level` |
| Coordinates | `035 Coordinate` |
| Centre lines | `036 Centre Line` |
| Text (general) | `040 Text` |
| Chinese text | `040 Ctext` |
| Drawing titles | `041 Titles` |
| Notes | `044 Notes` |
| Area labels / area boundaries | `047 Area` |
| Symbols | `050 Symbols` |
| North point | `051 North point` |
| Marks | `052 Marks` |
| Section / cut lines | `053 Cut lines` |
| Scale bars | `054 Scale Bars` |
| Key plan | `055 Key Plan` |
| Window marks / door marks | `057 Window Mark` / `058 Door Mark` |
| Hatch (general) / solid hatch | `060 Hatch` / `066 Solid Hatch` |
| Hidden lines (general) | `069 Hidden-Line` |
| Revision clouds / revision numbers | `071 Rev-Clouds` / `072 Rev-Nos` |
| Section linework (near / mid / far) | `091 Sec Layer 1` / `092 Sec Layer 2` / `093 Sec Layer 3` |
| Elevation linework (near / mid / far) | `094 Ele Layer 1` / `095 Ele Layer 2` / `096 Ele Layer 3` |
| Retaining wall | `162 Retaining Wall` |
| Waterproofing / insulation | `192 Waterproofing` / `193 Insulation` |
| Reinforcement / mesh | `197 Reinforcement` / `198 Mesh` |
| Non-bearing wall | `211 Nonbearing Wall` |
| Curtain wall | `214 Curtain Wall` |
| Parapet wall | `215 Parapet Wall` |
| Wall partition | `220 Wall Partition` |
| Concrete wall | `221 Wall Conc` |
| Brick wall | `223 Wall Brick` |
| Cubicle wall | `225 Wall Cubicle` |
| Existing wall | `226 Wall existing` |
| Glass wall | `227 Wall Glass` |
| Dry wall / plasterboard | `228 Wall Dry` |
| Floor slab | `230 Floors` |
| Floor above (hidden) | `231 Floor Above` |
| Balcony | `237 Balconies` |
| Stair / ramp | `240 Stair_Ramp` |
| Flat roof / pitched roof / canopy | `271 Flat roof` / `272 Pitch Roof` / `277 canopy` |
| Structure (general) / column | `280 Structure` / `281 Column` |
| Steelwork | `292 Steelworks` |
| Louvres (detail) | `299 Louvres` |
| Openings | `311 Openings` |
| Shutter | `312 Shutter` |
| Window / high window | `314 Window` / `317 High Window` |
| Door / glass door / access door | `315 Door` / `319 Glass Door` / `320 Access Door` |
| Shop front | `316 Shop Front` |
| Louvre (opening) | `318 Louvre` |
| Window sill / handle | `321 Window Sill` / `322 Handle` |
| Balustrade / handrail | `341 Balustrades` / `342 Handrail` |
| Ceiling | `350 Ceiling` |
| Sanitary fittings | `740 Sanitary` |
| Furniture / counter | `724 Furnitures` / `725 Counter` |
| Lift / escalator | `661 Lifts` / `664 Escalatrs` |
| Fire hydrant / FS equipment / FS shutter / sprinkler | `581 Fire Hydrant` / `582 FS Equip` / `583 FS Shutter` / `584 Sprinkler` |
| Carriageway edges / footpaths / car park | `813 Carriageway Edges` / `816 Footpaths` / `819 Carpark` |
| Hoardings | `916 Hoardings` |
| Landscaping | `980 Landscaping` |
| Title block / tables / schedules / legends | `010 Title Block` / `011 Table` / `045 Schedules` / `046 Legends` |

## Duplicate / near-duplicate layers in the file (kept exactly as uploaded)

These all exist in Sammy's file and are preserved in the template. Defaults for new drawings are marked ★ — confirmed by Sammy on 2027-01-01:

- `040 Ctext` ★ (Chinese text), `040 Text` ★ (general text), `040_Text`
- `052 Marks` ★, `052_Marks`
- `054 Scale Bars` ★, `054_Scale-Bars`
- `664 Escalatrs` ★, `664_Escalatrs`
- `011 Table` ★ (table frames with title block), `042 Table`
- `126 Retaining wall`, `162 Retaining Wall` ★ (building work)
- `299 Louvres` ★ (detail), `318 Louvre` ★ (opening in plan/elevation)
- `168 Retaining Foundation`, `127 Trench`, `141 Tunels` — spelling as uploaded
