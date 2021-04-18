Most modern web browsers include integrated tools that you can use to analyse the performance of the webclient.

Although the steps for doing so are similar between browsers, for simplicity this page will only show the steps for Chrome.

## Setup

1. Open Developer Tools

![ch_open_dev_tools](https://user-images.githubusercontent.com/6509348/115131042-17a16d00-a038-11eb-83fe-aa30a42487e0.png)

2. Go to Performance tab
3. Click Record button

![ch_record_button](https://user-images.githubusercontent.com/6509348/115131064-4e778300-a038-11eb-8660-23202dce942f.png)

## Measuring

Now perform the actions that you are trying to measure the performance of. (e.g. joining a large world, rendering a map with many entities)

Once you've finished, click `Stop` on the recording dialog.

![ch_dialog_stop](https://user-images.githubusercontent.com/6509348/115133613-07e05380-a04d-11eb-96a3-08575710c62e.png)

## Analysing results

Initially a summary of the time spent is shown:

![ch_summary](https://user-images.githubusercontent.com/6509348/115134143-00bb4480-a051-11eb-868e-7870910a3546.png)

The two main areas that should be noted are
1. Scripting
2. Rendering

Generally, `Scripting` should take up more time than `Rendering`.

---

If you switch to the **Call Tree** tab, you can see a top down view of what specifically takes the most time to execute

For example:

![ch_call_tree](https://user-images.githubusercontent.com/6509348/115134246-d918ac00-a051-11eb-94d1-1387dc162912.png)

Here you can see that the majority of the time spent in `Animation Frame Fired`. 

If you then expand `Animation Frame Fired`:

![ch_call_tree_render](https://user-images.githubusercontent.com/6509348/115133978-ba191a80-a04f-11eb-8413-9d78bb1d67ce.png)

Here you can see that the majority of the time spent rendering frames (5718 ms) was spent rendering the 3D parts of the game in `Game_Render3D` (4032 ms).

In turn, the majority of the time spent rendering the 3D parts of the game (4032 ms) was spent rendering the blocks in the world in `MapRenderer_RenderNormal` (2221 ms) + `MapRenderer_RenderTranslucent` (559 ms).

---

If you switch to the **Bottom-Up** tab, you can see a bottom up view of what specifically takes the most time to execute.

*(Note: for analysing the webclient's performance, this is usually less useful than the top down view, but can still provide some insight)*

For example:

![ch_bottom_up](https://user-images.githubusercontent.com/6509348/115134376-db2f3a80-a052-11eb-877f-83e8c056d25f.png)

Here you can see that
* 737 ms was spent in `drawElements` (actually drawing vertices)
* 728 ms was spent in `vertexAttribPointer` (setting up for drawing)
* 526 ms was spent in `bindBuffer` (setting active vertex buffer)
* 357 ms was spent in `_RenderNormalBatch`





