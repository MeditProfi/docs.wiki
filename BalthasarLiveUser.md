### VIDI Playout BalthasarLive Director User's Guide

#### UI overview
![BalthasarLive Director UI overview - idle](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_overview_idle.png)

BalthasarLive Director UI consists of the following elements:
* __Top-Left__: The sources list with the corresponding shortcut-keys
* __Top-Right__: Currently configured BalthasarLive servers list with their state. Each server can have one of the following states:
  * ![idle](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_ServerState_idle.png) – undefined state (not fully initialized)
  * ![cued](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_ServerState_cued.png) – the server is Cued and ready to go On-Air
  * ![taken](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_ServerState_taken.png) – the server is On-Air
* __Center__: Two preview windows – one for each BalthasarLive server. A thick green border shows focused server, that is the one accepting keyboard command at the moment

To move the focus press TAB. To choose the template – press number 1 to 6.

#### Template control
![BalthasarLive Director UI - template 5](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_overview_template3.png)

When operating inside the template, the shortcuts are:
| Shortcut       | Function                                                         |
|----------------|------------------------------------------------------------------|
| 1 .. 5         | set template mode                                                |
| 6              | make transition from one server to another                       |
| B,N,M          | set current template input                                       |
| Q .. ], A .. \ | select source signal for the current input                       |
| Backspace      | clean all template inputs (reset template)                       |
| F4             | Cue server                                                       |
| Spacebar       | Take (go on-air)                                                 |
| Escape         | leave current template and return back to template choose screen |


Templates can have up to 5 modes available (some templates use less). Commonly used template modes are:

| Thumbnail      | Mode description                                                 |
|----------------|------------------------------------------------------------------|
| ![same size windows](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_same_size_windows.png) | two same size windows over background |
| ![different size windows](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_diff_size_windows.png) | two different size windows over background |
| ![one DVE over background](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_one_dve_bkg.png) | one DVE over another input (or transparency – depending on the template and inputs' sources set) |
| ![one DVE over transparency](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_one_dve.png) | one DVE over transparency |
| ![Fullscreen left window](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_fullscreen_left.png) | First (left) window fullscreen |
| ![Fullscreen right window](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_fullscreen_right.png) | Second (right) window fullscreen |
| ![Fullscreen background](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_fullscreen_right.png) | Third input fullscreen (or transparency – depending on the template and inputs' sources set) |
| ![Fullscreen transparency](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_ctl_fullscreen_right.png) | Fullscreen transparency |

#### Setting sources for inputs

Each template supports up to 3 inputs. To choose current template input (i.e. window or background layer) – press the corresponding shortcut button: __B__, __N__ or __M__. The selected input is highlighted on preview with blue border and magenta background.

![Template inputs focus](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/BalthasarLive_UI_template_input_focus.png)

