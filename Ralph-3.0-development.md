## Asset & Core Unification

### Introduction
Ralph 3.0 is road toward Ralph simplication. Currently in 2.x series Ralph consists of 2 modules integrated with each other. Assets module and Core module. Core module has 'Device' model which is populated by auto-discovery. Assets module is focused around manual assets tracking, and thus has 'Asset' model. Integration between these 2 models can be sometimes difficult, since:

- when doing manual work it requires you to add Assets model
- then you configure it using second user interface on another Device model

## Changes in 3.x

1. We integrate `ralph_assets` and `ralph` into one simple package 
2. One base model - Asset, for use in Data Center area(child class DCAsset(Asset)), and Back Office area (BOAsset(Asset))
3. We remove `Device` model and move all configuration attributes such as components, procesors, memory, disk to the `Asset` model
4. Assets module has scan interface integrated. You can scan given asset by clickin 'Scan' button.
5. Asset view page will have Cards interface which shows particular information such as Components, IP Addresses, Scan information.
6. Todo: plan new scan interface for networks, or leave it as is.
7. DC View visualization remains the same - it already uses assets visualization.

 