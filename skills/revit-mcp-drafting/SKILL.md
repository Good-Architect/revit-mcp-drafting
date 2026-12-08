---
name: revit-mcp-drafting
description: Use when driving Autodesk Revit through an MCP server that runs IronPython (execute_revit_code), for safe scripted edits, Revit API workarounds, straight label leaders, lining up views on sheets, sheet renumbering, revisions and PDF export.
---

# Revit drafting through MCP

Rules for producing and editing drawing sets in Revit through an MCP server's code execution tool (IronPython 2.7 in pyRevit, tested on Revit 2026).

This skill is not compliance, engineering or legal advice. Scripts change the model: back it up, test on a copy, and check every change.

Practice specific settings (title block grid, sheet numbering scheme, drafting conventions, local compliance rules) belong in a separate house style skill or file loaded alongside this one. See examples/house-style-example.md in this repository for the shape of one.

## 1. Safety and workflow

- Work in the background, so the user can keep doing other work on their computer while you work in Revit:
  - Use only the Revit API (execute_revit_code, image exports, file transfer).
  - Don't use computer use (screenshots, clicks or typing) on Revit or any other app unless the user asks for it.
  - Don't change the user's active view, open views or selection, and don't make views active to work on them.
  - Keep each script short (one view or one task per call), so Revit is never frozen for long.
  - Check your work from exported PNGs, not from the user's screen.
- Never open a new Revit session or open a model yourself. If Revit is closed, stuck or showing a dialog you cannot clear, ask the user to restart it. If the user says they need to restart, stop immediately, confirm nothing is half written, and list what is left to do.
- The user may run a second Revit instance. Start every script with a guard on the model name, for example `if 'MyJob' not in doc.Title: raise Exception(doc.Title)`.
- Write scripts to a file, save each one into a scratch folder in the job folder under a NEW filename every time (re-saving the same name can serve stale content), then run it with execfile. If Claude runs somewhere other than the Revit machine (for example a cloud session linked to the computer), copy scripts across with the file bridge it has, and bring exported PNGs back the same way to look at them.
- Keep shared helpers in small modules (for example ids, units, export and failure handling in one; ground raycasts in another; geometry and materials; regions, lines, text and view creation) and execfile them at the top of each script, so each script stays short.
- Long jobs time out with a blank "Error" message, but Revit keeps working. Run one view per call, then query again to confirm the result.
- Every transaction gets a failure preprocessor: delete warnings, resolve errors that have resolutions, and call SetForcedModalHandling(False). A modal dialog blocks everything. If calls start failing with a blank error while get_revit_status says healthy, a dialog is probably open: ask the user to dismiss it and tell you what it said.
- Check visually after every change: export the sheet or view with ImageExportOptions (PNG), crop it, and look at it before reporting. For alignment work, make a side by side grid of the exported sheets. Save the model when a stage is done.
- Test risky scripted edits on a duplicate view first (Duplicate WithDetailing, named "ZZ TEST ..."), then delete the test view.
- Don't delete anything you haven't checked first. Deleting a view also deletes everything view specific in it, including raster images, sketch underlays, detail lines and text. Before a script deletes or recreates views (for example a helper that replaces a view of the same name), count ImageInstance elements per ImageType and check again afterwards. If an underlay disappears, tell the user straight away.
- The active view can't be deleted. Renumber it out of the way (for example SS102) or ask the user to switch views.
- New view names must be unique. Add a suffix (for example "SITE PLAN - OPTION B") rather than overwriting the user's view.
- If the MCP server has no selected elements tool, use `revit.uidoc.Selection.GetElementIds()` inside execute_revit_code, and `uidoc.GetOpenUIViews()` / `GetZoomCorners()` to see where the user is looking.
- In groups, ungroup, make the change, then regroup.
- Before modelling something the user asked for, list what is already in that area (walls, floors, generic models, with ids, created phase and geometry). They may have drawn part of it after sending the request. Build on their elements rather than adding duplicates, and tell them you used them.
- When the user sends a marked up screenshot, calibrate it before acting. Match two or more known elements (wall ends, boundary lines) to pixels to get the mm per pixel scale and origin, then pull out the markup pixels to get their curves in model coordinates. If the markup conflicts with a rule in the user's house style file, flag it and ask before changing anything.

## 2. Revit API gotchas (IronPython, Revit 2026)

- Element ids: `DB.ElementId(System.Int64(i))` (with `import System` in inline code; a plain int fails with "Multiple targets could match"), and read ids with `.Value`. Convert ids to int or str before `json.dump`, because IronPython longs (`123L`) corrupt JSON files.
- Wall height: set `WALL_HEIGHT_TYPE` to `ElementId.InvalidElementId` before writing `WALL_USER_HEIGHT_PARAM`. Until you do, the height is read only.
- Recreating a footprint roof: take the level from `ROOF_BASE_LEVEL_PARAM`, not `roof.LevelId`. Call `doc.Create.NewFootPrintRoof(curveArray, level, roofType, clr.Reference[DB.ModelCurveArray](DB.ModelCurveArray()))`, then `set_DefinesSlope` / `set_SlopeAngle` on each model curve.
- Level based family instances: place at Z = 0 relative to the level, or set `INSTANCE_FREE_HOST_OFFSET_PARAM` to 0 afterwards. Passing an absolute Z doubles the offset.
- Solid fill: find the FillPatternElement whose `GetFillPattern().IsSolidFill` is true. `GetFillPatternElementByName` fails in some views.
- Edit families properly: build parts (for example window frames) into the family itself so they move with it, never as separate stand in elements.
- Use DirectShape for site elements that families don't cover well (Corten walls, pool fences, gutters, downpipes), with a clear name that says what it is and its levels (for example "Retaining wall RL 10.00-10.45").
- Toposolid excavation fails silently when the cutting floor shares an edge exactly with another floor that already cuts the topo (for example turf against a planter). Shrink the new floor's outline by about 5 mm, call `ExcavateBy`, then check that `JoinGeometryUtils.IsCuttingElementInJoin(doc, floor, topo)` is true and raycast the topo surface to confirm the ground really dropped.
- To place a new excavating floor beside an existing one, read the existing floor's outline from `doc.GetElement(floor.SketchId).Profile` and keep the new outline about 5 mm clear of those edges and of wall faces.
- Property lines have no sketch. Read their curves from `pl.get_Geometry(opt)` with `opt.IncludeNonVisibleObjects = True`.
- PDF export: `PDFExportOptions` with Combine = True, FileName, PaperFormat Default, Zoom 100%, and crop boundaries, scope boxes, reference planes and unreferenced view tags hidden, then `doc.Export(folder, List[ElementId](sheetIds), options)`. RasterQuality High gives roughly 0.6 MB per A1 sheet and Medium roughly half that. There is no `PDFExportQualityType.DPI150` member.
- Always open output files with `with open(...) as fh:` in IronPython. An unclosed file is cut off at 32 KB.
- Moving a section's crop box doesn't move its head in plan views, so don't use it to shift a section bubble. Move the view title instead.
- Detail lines are clipped by a view's crop region, but text notes aren't when annotation crop is off. Diagram linework (sun paths, wind arrows) must sit inside the crop.
- Revision clouds: check the scallops bulge outward. A cloud sketched in the wrong direction draws inside out.
- For downpipes and gutters, find the wall faces with a ReferenceIntersector across walls, floors, windows and doors. Check that each gutter's outward normal faces away from the building. Downpipes should run down the wall face and swan neck up to the eaves gutter.

## 3. Leaders must be straight

Every label leader is horizontal (preferred) or vertical. No angled or kinked leaders anywhere in the set.

Audit: any TextNote leader where both the X difference and the Y difference between Anchor and End exceed 0.6 mm is angled and must be fixed. Also check that the Elbow lies on the line from Anchor to End.

How to fix:
1. Put notes in a column beside the view: left column right aligned, right column left aligned, about 4 mm (paper) clear of the drawing or crop.
2. Attach the leader at the note's top line. Move the note vertically until Anchor.Y equals End.Y, then set the Elbow to the midpoint so there is no kink.
3. Stack notes top down in order of target height, with a gap of at least 2 mm (paper) between them.
4. Resolve clashes by sliding the leader END along the element it points to:
   - along a horizontal layer, slide in x;
   - along a wall, edge or other vertical element, slide in y;
   - within a region, slide in y.
   Only slide within that element's extent.
5. If a side column cannot fit the note, move it to the other side, or put it above or below the view with a vertical leader (attach at the bottom line when above, the top line when below). Move view titles or general notes to make room.
6. Thin stacked layers (membranes, adhesives) usually take vertical leaders down to a row of numbers below the detail, spaced at least 12 mm (paper) apart. Demote very long vertical leaders and try other options first.
7. Labels that are a number with a separately drawn line, or typos like ".6", must be converted to real text leaders ("6.").

After fixing, run the audit again and export the view to check.

## 4. Lining up views on sheets

Record the actual grid coordinates for your title block in your house style file. The methods:

- Repeated items sit at IDENTICAL sheet coordinates on every sheet in a series. On plan sheets, the plan title, legends and the north arrow are in exactly the same place on every sheet. Copy the positions from the first sheet and never eyeball them. When the user moves one, copy its position AND rotation to every sheet.
- Title blocks sit at (0, 0) on every sheet. Check this first.
- Site plans in a series (site, demolition, cut and fill, stormwater, roof, notification, site analysis): give every view the same scale and the same crop box. Then place each viewport so the same model point lands on the same sheet point. Use `vp.GetProjectionToSheetTransform()` together with `view.GetModelToProjectionTransforms()[0].GetModelToProjectionTransform()` to map the model point to the sheet, then move the viewport by the difference. After moving, check that the lot corners land on identical sheet points on every sheet and that nothing falls off the page.
- Floor plans of different storeys: use the same model to sheet mapping so the levels overlay vertically on the page. Use dependent views with matching crops when one plan is a different width.
- Plan sheet titles: dependent views show names like "GROUND FLOOR - Dependent 2". Set Title on Sheet (`VIEW_DESCRIPTION`) to the sheet name, give every viewport in the series the same titled viewport type and detail number 1, and place all titles at one spot that is clear on every sheet (section bubbles and boundary lines move between sheets). Check every sheet's title band side by side.
- A view at a different scale that must match a series (for example one view at 1:100 in a series at 1:200): keep the same model to sheet mapping, enlarge only that view's crop if its diagrams need room, redraw its annotation to fit, and check nothing runs off the page.
- View titles: set `vp.LabelOffset` so each title sits at the same sheet coordinate on every sheet, and set the same `vp.LabelLineLength`. Check that the viewport type actually shows a title. Some types hide it.
- Legends and tables must stay clear of the title strip. Keep the viewport box bottom above it.
- Detail sheets: use a fixed grid (for example 2 x 2, each cell holding the main detail with its enlargement to the right). Left aligned viewport boxes share one x per column; rows share one top y. A single detail sheet uses the same top left grid origin.
- Align details by viewport box edges (GetBoxOutline), not by view centres. Move with SetBoxCenter, offset by the box delta.
- Within a sheet, line up related views along a shared top or left edge, with even gaps between them.

## 5. Renumbering sheets

- Rename every sheet to a temporary number first, then to its final number, so numbers never collide.
- Update every text reference to sheet numbers in one pass, using an old to new mapping on whole sheet number tokens (for example an A followed by three digits). Special case ranges such as "A410 - A425" whose ends move to different series, and check references like "1/A415".
- Callout and section tags and the sheet list update automatically. Text notes and any scripts that generate details do not, so update the generator sources too.
- Check the cover sheet list afterwards.

## 6. Revisions

Add a revision to every sheet with Revision.Create, then append it with SetAdditionalRevisionIds. Keep the date format and the drawn and checked initials of the existing revisions, and flag any date typos instead of silently changing them.

## 7. Keeping figures consistent

When a figure changes (an area, a volume, a height), regex search every text note in the model for the old value. The same figure often sits in several views (plans, tables, calculations, general notes), and a missed one leaves the set contradicting itself. Compute areas and volumes from model geometry (raycasts or element data), never estimate them.

## 8. Issuing a set

- Export sheets in sheet number order as one combined PDF. Never overwrite a PDF that is already there; use a new name that includes the revision and date. Check the page count and render a page or two before reporting.
- Email connectors often can only attach small files. Export a medium quality email copy (under 10 MB) as well, and give the user the file name and folder if you can't attach it.
