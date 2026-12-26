# Tamagotchi

This project was done under the guidance of the [Hack Club Uplink Tamagotchi Guide](https://uplink.hackclub.com/guide/tamagotchi/overview) and will be used for my Uplink admission.

## Intro

For this project, I wanted to make a Tamagotchi that would reside mostly in my workspace. The wall right next to my desk serves as the perfect spot. Since I do most of my work at my desk, I didn't want it to be too distracting or bulky, so I chose a minimalistic, slim design.

## Function

This Tamagotchi reacts and changes faces depending on how frequently you interact with it. It blinks and makes fun faces when played with, or slowly falls asleep when there's no interaction.

 ## 3D Model
<img width="870" height="598" alt="Screenshot 2026-12-25 at 9 33 52 PM" src="https://github.com/user-attachments/assets/dff988c9-8b01-4f1f-892f-f4b00856f830" />
<img width="887" height="609" alt="Screenshot 2026-12-25 at 9 33 28 PM" src="https://github.com/user-attachments/assets/f7f138fd-2d78-4b35-a61d-28f005c9adb9" />


## PCB 
<img width="467" height="531" alt="Screenshot 2026-12-23 at 12 18 12 AM" src="https://github.com/user-attachments/assets/aa029a5c-f3c8-4e70-a7ac-d91357af4079" />

## Wiring (Off-Board Parts)
Only the battery will live off the board **Battery (`BT2`)** → `Pin 21 (+)` = Red wire (`+`), `Pin 22 (-)` = Black wire.

## BOM

| Part | Qty | Price | Link |
| :--- | :---: | :---: | :--- |
| TFT Display 1.28 Inch | 1 | $4.15 | [AliExpress](https://www.aliexpress.us/item/3256811856877476.html)|
| Seeed Studio XIAO ESP32-C3 | 1 | $5.84 | [Alibaba](https://www.alibaba.com/pla/Seeed-Studio-XIAO-ESP32C3-Mini-WiFi_1602040479445.html?mark=google_shopping&biz=pla&searchText=development+boards+kits&product_id=1602040479445&pcy=us_en&src=sem_ggl&field=UG&from=sem_ggl&cmpgn=24624701967&adgrp=206545377327&fditm=&tgt=pla-2514043678066&locintrst=&locphyscl=9032064&mtchtyp=&ntwrk=g&device=c&dvcmdl=&creative=834671013100&plcmnt=&plcmntcat=&aceid=&position=&gad_source=1&gad_campaignid=24624701967&gbraid=0AAAAAD8m77rPlpXPkn69SE1nOT7Oevlr1&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-5sCnjaiOcYJ_kK2Moo3L7s2NWiLRNqq7HRSHA2gkbnnEDvD-hC9RYaAkWPEALw_wcB)|
| 360 Degree Rotary Encoder EC11 With Push Button 5Pin | 1 | $1.38 | [AliExpress](https://www.aliexpress.us/item/3256807457768762.html?spm=a2g0o.productlist.main.1.14a068b6rQqmS9&algo_pvid=6d697b2b-ef57-45b2-b801-83030d4cefab&algo_exp_id=6d697b2b-ef57-45b2-b801-83030d4cefab-0&pdp_ext_f=%7B%22order%22%3A%225570%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.52%211.35%21%21%211.52%211.35%21%402101e75417979866894884199e0fec%2112000041630839409%21sea%21US%217699251487%21X%211%210%21n_tag%3A-29919%3Bd%3Afb032ffa%3Bm03_new_user%3A-29895%3BpisId%3A5000000223205795&curPageLogUid=JDQTMAKMUQCq&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007644083514%7C_p_origin_prod%3A)|
| 3.7V Lithium Li-ion Polymer Battery  | 1| $3.69 | [AliExpress](https://www.aliexpress.us/item/3256802231753256.html?src=google&src=google&albch=shopping&acnt=677-394-9260&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=_oFgTQeV&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256802231753256&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=24543345277&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=24532179570&gbraid=0AAAABCtupDONpCJeUdw2BbT_2c4xUdCKW&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-5CjAHaE_0u5U1PkqruVg-WzabNleLrgDXltyRo40i-AqnQT1Jqz54aAovPEALw_wcB&gatewayAdapt=glo2usa) |
| Passive Piezo Buzzer | 1 | $1.97 | [AliExpress](https://www.aliexpress.us/item/3256806026983317.html?src=google&snps=y&src=google&albch=shopping&acnt=708-803-3821&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256806026983317&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=20542171667&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=18545443176&gbraid=0AAAAAD6I-hGF1ahuOCBhEDJcr-EUGS7Ur&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-61IbZgIvpAgclj6VGZPSaaAD8zliIfdym3jlfaakSunU98vkxOtDEaAls3EALw_wcB&gatewayAdapt=glo2usa)|

## Quote
<img width="1469" height="693" alt="Screenshot 2026-12-25 at 10 32 45 PM" src="https://github.com/user-attachments/assets/26459374-0a76-4229-bb07-962fad31bd79" />
