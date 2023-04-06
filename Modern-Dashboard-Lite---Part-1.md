![1](https://user-images.githubusercontent.com/84282504/230358938-8df68e07-82b5-44e5-ba7b-ec7b8bd4e9d1.gif)

Part 1 is the topbar section. This where the person and the light cards exist. 

Person cards design belongs to Rhysb from the community. I just tweaked it a bit. Rhysb has many designs and codes based on css on the mushroom page at the community. 

You can check his work at:

https://community.home-assistant.io/t/mushroom-cards-build-a-beautiful-dashboard-easily/388590/6334

Okay lets start with the code. 

Topbar has two main screens. First visible one is where the chips exist. The second part is the light control page. You can swipe from right to left navigate between pages. 

Line 7 is the part where two pages are clarified with swiper card code. Line 19 is where the first visible part starts. Line 1850 is the part where the second page(Light control page) starts. 

![image](https://user-images.githubusercontent.com/84282504/230360879-6bd1949e-3eae-4136-9962-3315dc8025e1.png)

Line 23 is where the menu chip exist. This chip activates the kiosk mode with a single tap feature. Kiosk mode simply disables the sidebar and topbar of home assistant to give the user a complete full page experience. When you tap menu icon page displays as full screen. To exist just double tap the menu icon. 

![image](https://user-images.githubusercontent.com/84282504/230361341-db8475fc-2c03-4a28-b7bd-2c9afaa9bcfd.png)

To activate the kiosk mode certain code should be written into the configuration raw. To do that 

![image](https://user-images.githubusercontent.com/84282504/230361620-f1b5fd08-0276-492c-a7b2-b851b075cdf2.png)


CLick on the three dots and choose Raw Configuration Editor. 

Your configuration sample should be like for Kiosk mode to function properly. 

![image](https://user-images.githubusercontent.com/84282504/230361805-2d5ca6bc-9f1d-4320-9042-69d159002892.png)

Line 38 is the place where person card starts. First card is for myself. I used browser mode to display this card. When you click the person chip a browser mode popup appear and person card will be inside of that popup. 

![image](https://user-images.githubusercontent.com/84282504/230362338-49617c39-87f4-4c79-aabf-28beaf5bc957.png)




