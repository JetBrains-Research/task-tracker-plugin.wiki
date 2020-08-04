This guide provides a step-by-step instruction to installing **Activity Tracker** and **Codetracker** plugins for **PyCharm** IDE.

**FAQ:**

<details><summary>Why should I install two plugins?</summary>
<p>

**Codetracker** allows to only detect _code_ changes. **Activity Tracker** allows to detect IDE interactions. You need to install both plugins, otherwise **Codetracker** will raise an error.

</p>
</details>

<details><summary>When <b>codetracker</b> is installed the <b>codetracker</b> panel is empty. What should I do?</summary>
<p>

If the **codetracker** panel is empty, please install the **[JavaFX Runtime for Plugins](https://plugins.jetbrains.com/plugin/14250-javafx-runtime-for-plugins)**.
You should follow the [Installing **Activity Tracker**](#installing-activity-tracker) guide, but replace 
_Activity Tracker_ name into _JavaFX Runtime with Plugins_ name:

<img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/javaFX_1.png" width="600">

<img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/javaFX_2.png" width="600">

</p>
</details>

### Table of Contents:
- [Installing **Activity Tracker**](#installing-activity-tracker)
- [Installing **Codetracker**](#installing-codetracker)

### Installing **Activity Tracker**:
1. Open **PyСharm**, open a project or create a new one.

2. Open the **Preferences** dialog.

   <details><summary>More details</summary>
   <p>
   
   To open the **Preferences** dialog press the <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_1.png" width="30"> button:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_2.png" width="600">

   **Note:** if there is no such button on the panel, then press: **PyCharm -> Preferences**:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_3.png" width="250">

   </p>
   </details>

3. Go to the **Plugins** section. To find the **Activity Tracker**, type _Activity Tracker_ into the search bar.

   <details><summary>More details</summary>
   <p>

   Different versions of **PyCharm** have various interfaces for the search. You can find them below. Press **Browse repositories...**

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_4.png" width="600">

   and type _Activity Tracker_ into the search bar in the window:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_5.png" width="600">

   **Note:** in case the search bar is shown directly in the first window, just type the name of the plugin there:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_6.png" width="600">

   </p>
   </details>

4. Choose  **Activity Tracker** in the list and press the **Install** button.

   <details><summary>More details</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_7.png" width="600">

   **Note:** If a confirmation dialog is shown, then press the **Accept** button:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_8.png" width="600">

   </p>
   </details>

5. Restart **PyCharm**.

   <details><summary>More details</summary>
   <p>
   
   **Note:** you can restart **PyCharm** once after installing both plugins.

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_9.png" width="600">

   **PyCharm** will be restarted. If that didn't happen for some reason, press the **Ok** button in the **Preferences**  dialog:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_10.png" width="600">

   Then press the **Restart** button:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_11.png" width="600">

   </p>
   </details>

6. When PyCharm has restarted, you will see the following note in the bottom right corner: **Activity tracker: on**.

   <details><summary>More details</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_12.png" width="250">

   **Note:** If you do not see the note, press the <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_13.png" width="30"> button in the bottom left corner to show the panels:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_14.png" width="250">

   </p>
   </details>

### Installing **Codetracker**:

1. Download the **codetracker-1.1.zip** file at the following [link](https://github.com/JetBrains-Research/codetracker/releases/tag/1.1).

   <details><summary>More details</summary>
   <p>
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/zip_download.png" width="600">

   **Note:** if the download confirmation message appears, click **Keep file**.

   </p>
   </details>

2. Open the **Preferences** dialog.

   <details><summary>More details</summary>
   <p>
   
   To open the **Preferences** dialog press the <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_1.png" width="30"> button:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_2.png" width="600">

   **Note:** if there is no such button on the panel, then press: **PyCharm -> Preferences**:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_3.png" width="250">

   </p>
   </details>

3. Go to the **Plugins** section and press **Install plugin from disk...**.

   <details><summary>More details</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_15.png" width="600">

   **Note:** if there is no the button, press the <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/cogwheel.png" width="30"> button and choose **Install plugin from disk…**:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_16.png" width="250">

   </p>
   </details>

4. Choose **the downloaded file** and press **Open**.

   <details><summary>More details</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_17.png" width="600">

   </p>
   </details>

5. Restart **PyCharm**.

   <details><summary>More details</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_18.png" width="600">

   After that **PyCharm** will be restarted. If that didn't happen, press the **Exit** button:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_19.png" width="600">

   </p>
   </details>

6. When PyCharm has restarted, you will see the title **codetracker** on the right side of the IDE.

   <details><summary>More details</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_20.png" width="250">
   
   Press the title **codetracker** to open the start **codetracker** panel and follow the instructions:
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/codetracker.png" width="600">

   **Note:** If you do not see the note, press the <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_13.png" width="30"> button in the bottom left corner to show the panels:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/image_14.png" width="250">

   </p>
   </details>
   



