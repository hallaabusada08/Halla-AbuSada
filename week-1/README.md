1-اول اشي انشأت ros2_workspace باستخدام mkdir وبعدين دخلت جوا الفولدر 

2-وبديت اضيف الباقي ( src , logs , config ) باستخدام نفس الكومند mkdir 

3-بعدها ضفت README.md داخل ros2_workspace باستخدام touch وعشان اكتب النص جواها كتبت nano README.md والصقت النص

4-عشان نحفظه ctrl + o وبعدين enter ومنطلع من الملف ctrl + x وتاكدت من وجود النص باستخدام cat README.md 
```text
~/ros2_workspace$ cat README.md
# ROS 2 Workspace
This workspace is prepared for ROS 2 development.
- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
```
5-دخلت على ملف config باستخدام cd config وبعدين اضفت touch setup_notes.txt وفتحته عشان اكتب النص ب nano 

6-عشان نحفظه ctrl + o وبعدين enter ومنطلع من الملف ctrl + x وتاكدت من وجود النص باستخدام  cat setup_notes.txt
```text
~/ros2_workspace/config$ cat setup_notes.txt
Configuration files will be placed here.
 ```

7-حملت tree ب  sudo apt install tree

8-فتحت الtree تبعت ros2_workspace هيك tree ros2_workspace

9-نسخت الي طلع معي وكتبت cd عشان نرجع للاول 

10-كتبت touch workspace_structure.txt عشان نضيف ملف ونلصق فيه محتوى الtree 

11-كتبت nano workspace_structure.txt وعملت لصق للي طلع معي فوق  

12-عشان نحفظه ctrl + o وبعدين enter ومنطلع من الملف ctrl + x وتاكدت من وجود النص باستخدام cat workspace_structure.txt
 ```text
ros2_workspace
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src

4 directories, 2 files
 ```
