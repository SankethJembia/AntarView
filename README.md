# Liver Model Assessor

Windows desktop viewer for inspecting a reconstructed liver mesh and comparing it with a liver mask on the source MRI.

## Open a mesh

Launch `LiverModelAssessor.exe` from the packaged app folder and choose **Open mesh…**. A mesh can also be passed as the first argument. The [measurement block](src/test/resources/measurement-block.obj) is a sample with dimensions of 40 × 30 × 20 model units.

- **View.** Drag to orbit, middle-drag to pan, scroll to zoom, or use **Reset view**.
- **Slice.** Select X, Y, or Z and move the slider. The cross-section shows where the plane intersects the mesh. Enable **Clip 3D model** for a cutaway and use **Flip kept side** to inspect the other half.
- **Measure.** Select **Pick two points** and click the surface twice. The result is the straight-line distance between those points. **Clear** removes the markers.
- **Units.** The viewer starts in model units. Use **Set scale…** to enter millimetres per model unit if the exporter’s scale is known. Open a new mesh to start with its own scale.

## Open an MRI case

1. Choose **Open MRI case…** and select the STL or OBJ, source MRI, and corresponding liver mask. The MRI and mask must be scalar 3D `.nii` or `.nii.gz` files in the same NIfTI spatial frame. The mask uses zero for background and positive values for liver. Select **Use mm if NIfTI spatial units are unspecified** only if you have confirmed that the files use millimetres.
2. The default **Unknown mesh coordinates** option opens the standalone mesh alongside the MRI and mask. If the exporter writes MRI RAS+ millimetres, choose **Mesh already in MRI RAS+ mm**. For a different known coordinate system, provide a 4 × 4 text matrix that maps the exported coordinates to MRI RAS+ millimetres. Use four whitespace-separated numbers per row and a final row of `0 0 0 1`.
3. Scroll through the sagittal, coronal, and axial views and check the gold liver-mask outline and dashed teal mesh outline. Click a slice to move the shared crosshair. With a valid transform, clicking the 3D mesh also moves the crosshair to that surface point.
4. Review the placement in all three planes, then choose **Confirm and compare**. The app reports unsigned median and 95th-percentile vertex-to-surface distances in millimetres in both directions. The results can differ with mesh sampling density.

When the mesh alignment is missing or invalid, you can use the standalone mesh and MRI with its liver-mask outline. The sidebar disables surface comparison and shows the alignment status. After a new case opens, the previous comparison results are cleared.

## Build

Use a Windows x64 environment with JDK 21 and Maven. From this directory in PowerShell:

```powershell
mvn package
java -jar target/app/liver-model-assessor.jar
```

The Maven build stages the Windows VTK runtime alongside the app JAR. Tests cover mesh operations, NIfTI orientation and units, placement in all three MRI planes, and surface distances on synthetic data.

Build the Windows application image with JDK 21:

```powershell
jpackage --type app-image --name LiverModelAssessor --app-version 0.5.1 --input target/app --main-jar liver-model-assessor.jar --dest target/individual-files-release --add-modules 'java.desktop,java.logging,java.management,jdk.unsupported'
```

Launch `target/individual-files-release/LiverModelAssessor/LiverModelAssessor.exe`. Keep the whole app folder together so the launcher can find its runtime and dependencies.
