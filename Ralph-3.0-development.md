## Asset & Core Unification
### History background

Q: Why there are 2 modules Core & Assets ? 

`Core Discovery` was the first module which discovered Devices objects. The purpose of this module was to discover  basic device information(components, configuration) which was not managed manually. After some time we needed to have full-featured manual asset tracking with Purchase process. `Discovery` module didn't manage Stock management(offline Assets), didn't have asset lifetime, status, warehouse management, license management, and support management with some financial info. 

That's why we created `Asset` module to bring some order to asset management, because it manages your asset lifetime easily:

* you purchase some hardware and put asset information manually
* then you can discover some hardware information. But you need to assign scanned device information with Purchased Asset Information, to know, how it apperared in data center, what was the lifetime.

## Limitations of 2.x

When you want to just discover new Data Center and start from scratch it is still possible but requires you to:

* __import asset financial information first__
* then scan networks and assign to the assets
* dual models (Device and Asset) which handles separate information
* dual models
** Device type=Rack in Core, and Rack in Assets
* Device type=DC in Core, DC model in Assets


### Ralph 3.0 simplification
Ralph 3.0 is road toward Ralph simplication. 

1. We integrate `ralph_assets` and `ralph` into one simple package 
2. One base model - Asset, for use in Data Center area(child class DCAsset(Asset)), and Back Office area (BOAsset(Asset))
3. We remove `Device` model and move all configuration attributes such as components, procesors, memory, disk to the `Asset` model
4. Assets module has scan interface integrated. You can scan given asset by clicking 'Scan' button.
5. Asset view page will have Cards interface which shows particular information such as Components, IP Addresses, Scan information.
6. Todo: plan new scan interface for networks, or leave it as is.
7. DC View visualization remains the same - it already uses assets visualization.

### Ralph 3.0 Scanning

1. Basically we reuse scan module, modifing only Device/Asset  models and addition process. If you add new device you will be always redirected to the 'Add asset form'. 

But there are 2 possible scenarios:

* "One Shot Scan" - scan existing Asset from Asset interface - when you already added it from csv import, or purchase process, and it has management addresses assigned, you can scan its components and software.
* "Networks Scan" - you want to know which Assets are not yet discovered or you don't know they exist in your data center. In this case we reuse existing ui/networks scan to show you information about new ip addresses which appeared.

In "Networks Scan" scenario alghoritm:
* if no Asset uses detected management ip address, we will show it in red color(unknown device). You will have 2 options then: assign it with existing Asset, or create completely new Asset. After clicking on `New Asset`, it will guide you to generic Add Asset screen with prepopulated model name, hostname, and ip address. When you choose `Existing asset` you will select from Asset List existing Asset.

Scan only touches following information:

- asset components(processors, detected network cards, disk shares, disk mounts)
- detected software(operating system, installed software)

We leave out to you the decision what the correct model - we will only show you "detected model" as some form of hint, to have clean models database managed manually. So if you decide to keep it, you can so.


### Ralph 3.0 screenshots & models

![Admin panel](https://cloud.githubusercontent.com/assets/552398/7513812/8b33c912-f4b7-11e4-9f7f-129efeb334b4.png)
