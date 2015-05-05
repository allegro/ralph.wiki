# Ralph 3.0 development plans

Ralph 3.0 is road toward Ralph simplication. Currently in 2.x series Ralph consists of 2 modules integrated with each other. Assets module and Core module. Core module has 'Device' model which is populated by auto discovery. Assets module wich is focused on manual assets tracking has 'Asset' model. Integration between these 2 models can be difficult, since:

- it requires you to add Assets model
- then you configure it using second user interface

That's why we decided to join it into one model: 'Asset'. We remove old 'Device' object, and move all configuration attributes, such as:

- components (processors, memory, disks)

into Asset model. 

In addition we decided to separate Asset model into DCAsset which inherits from Asset, and separate BOAsset which also inherits from Asset model. This way, you can have 2 distinct tables from data center and back office devices, which have common ancesstor.

