Этот туториал поможет установить **плагины Activity Tracker и Codetracker** для **Pycharm**. 

**Часто задаваемые вопросы:**

<details><summary>Почему нужно установить два плагина?</summary>
<p>

Плагин **Codetracker** позволяет отслеживать _только_ изменения кода. Для отслеживания действий в IDE используется плагин **Activity Tracker**. Его обязательно необходимо установить, так как в противном случае при попытке запуска **Codetracker** Вы увидите сообщение об ошибке.

</p>
</details>

<details><summary>После установки плагина панель <b>codetracker</b> пустая. Что мне делать?</summary>
<p>

Если панель **codetracker** пустая, пожалуйста, установите **[JavaFX Runtime for Plugins](https://plugins.jetbrains.com/plugin/14250-javafx-runtime-for-plugins)**.
Для этого необходимо следовать алгоритму [Установка плагина **Activity Tracker**](#user-content-Установка-плагина-activity-tracker), 
но заменив при вводе _Activity Tracker_ на _JavaFX Runtime for Plugins_:

<img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/javaFX_1.png" width="600">

<img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/javaFX_2.png" width="600">

</p>
</details>

### Содержание:

- [Установка плагина **Activity Tracker**](#user-content-Установка-плагина-activity-tracker)
- [Установка плагина **Codetracker**](#user-content-Установка-плагина-codetracker)

### Установка плагина **Activity Tracker**:

1. Открыть **PyСharm** и какой-нибудь проект в нем (или создать новый).

2. Открыть окно **Settings**.

   <details><summary>Подробнее</summary>
   <p>
   
   Для этого нажать **File -> Settings**:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_1.png" width="250">

   </p>
   </details>
   
3. В появившемся окне в разделе **Plugins** нужно найти плагин **Activity Tracker**. 

   <details><summary>Подробнее</summary>
   <p>
   
   Для этого в строке поиска нужно ввести **Activity Tracker**:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_2.png" width="600">
   
   **Важно:** если строки для поиска нет или плагин не ищется, нужно нажать на кнопку **Browse repositories…** и ввести **Activity Tracker** там:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_3.png" width="600">

   </p>
   </details>
   
4. В списке выбрать плагин **Activity Tracker** и нажать на кнопку **Install**.

   <details><summary>Подробнее</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_4.png" width="600">
   
   **Важно:** если появится окошко для подтверждения, то необходимо нажать **Accept**:
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_5.png" width="600">

   </p>
   </details>
   
5. Затем необходимо перезагрузить **PyCharm**.

   <details><summary>Подробнее</summary>
   <p>
   
   **Важно:** перезагрузить **PyCharm** можно один раз после установки обоих плагинов.

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_6.png" width="600">

    После этого **PyCharm** будет перезагружен. Если он не сделал это автоматически, то в окне **Settings**
    необходимо нажать **Ok**:
    
    <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_7.png" width="600">
    
    **Важно:** Если появится окно для подтверждения, то необходимо нажать **Restart**:
    
    <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_15.png" width="600">

   </p>
   </details>
   
6. После перезагрузки в правом нижнем углу появится надпись **Activity tracker: on** (или **Activity tracker: …**, если надпись не влезает целиком).


   <details><summary>Подробнее</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_8.png" width="600">
   
   **Важно:** Если этого не случилось, то нужно нажать на кнопку <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_9.png" width="30"> в левом нижнем углу для отображения нужных панелей:
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_10.png" width="250">

   </p>
   </details>


### Установка плагина **Codetracker**:

1. Необходимо скачать **codetracker-1.1.zip** файл по [ссылке](https://github.com/JetBrains-Research/codetracker/releases/tag/1.1) на свой компьютер.

   <details><summary>Подробнее</summary>
   <p>
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/zip_download.png" width="600">

   **Важно:** если появится сообщение о подтверждении скачать, необходимо нажать **Все равно скачать**.

   </p>
   </details>
   
2. Открыть окно **Settings**.

   <details><summary>Подробнее</summary>
   <p>
   
   Для этого нажать **File -> Settings**:

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_1.png" width="250">

   </p>
   </details>
   
3. В появившемся окне в разделе **Plugins** нажать на кнопку **Install plugin from disk…**.

   <details><summary>Подробнее</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_11.png" width="600">
   
   **Важно:** если у Вас более старая версия **PyCharm**, то кнопка **Install plugin from disk…** находится в этом же окне:
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_12.png" width="600">

   </p>
   </details>
   
4. Выбрать на компьютере **скачанный файл** и нажать **Ok**.

   <details><summary>Подробнее</summary>
   <p>

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_13.png" width="250">

   </p>
   </details>
   
5. Затем необходимо перезагрузить **PyCharm**.

   <details><summary>Подробнее</summary>
   <p>
   
   **Важно:** перезагрузить **PyCharm** можно один раз после установки обоих плагинов.

   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_6.png" width="600">

    После этого **PyCharm** будет перезагружен. Если он не сделал это автоматически, то в окне **Settings**
    необходимо нажать **Ok**:
    
    <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_7.png" width="600">
    
    **Важно:** Если появится окно для подтверждения, то необходимо нажать **Restart**:
    
    <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_15.png" width="600">

   </p>
   </details>
   
6. После перезагрузки справа на вертикальной панели появится надпись **codetracker**.

   <details><summary>Подробнее</summary>
   <p>
   
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_16.png" width="250">
   
   Нажмите на надпись **codetracker**, чтобы открыть стартовую панель **codetracker** и следуйте инструкциям:
            
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/macOS/codetracker.png" width="600">
   
   **Важно:** Если этого не случилось, то нужно нажать на кнопку <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_9.png" width="30"> в левом нижнем углу для отображения нужных панелей:
      
   <img src="https://github.com/JetBrains-Research/codetracker/wiki/images/pycharm/linux_windows/image_10.png" width="250">

   </p>
   </details>
   
   
