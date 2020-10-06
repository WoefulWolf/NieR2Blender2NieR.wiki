* Select the problematic object in Blender.
* Enter `Edit Mode`, select the problematic vertices, press `M` and choose `By Distance`.
<img src="https://i.imgur.com/iVcYTPh.png" width=600/>

* Now to restore the UV islands splits, go to the `UV Editing` workspace.
* Run the `Seams From Islands` operation under the `UV` section.
<img src="https://i.imgur.com/b4TtGAR.png" width=600/>

* This should have these red lines (seams) appear on your object.
<img src="https://i.imgur.com/iUStWdS.png" width=600/>

* Select one of these seam edges and run the `Select Similar - Seam` operation.
<img src="https://i.imgur.com/5oQQ7Bw.png" width=400/>
<img src="https://i.imgur.com/79cCeln.png" width=445/>

* This should select all the seams. Now press the `V` key and `Right-Click` (to cancel any transformation).
<img src="https://i.imgur.com/kVcoxTl.png" width=600/>

* This process is recommended whenever a person uses the `Merge` operation that might join UV islands as well.
* To fix visible seams that may occur at split seams, look into custom split normals (no wiki page as of now).