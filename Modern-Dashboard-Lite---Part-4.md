Part 4 

![image](https://user-images.githubusercontent.com/84282504/230923537-5b3aec49-58e9-4f0b-8e6c-2891b1444264.png)

This part consists of three sections. One with the main page, second and third with the cameras. 

![image](https://user-images.githubusercontent.com/84282504/230923763-c59ddd31-861f-44d2-8c79-8aaa9fb5122d.png)

Swipe card is used here to divide sections. 

First section : Starting from line 5

![image](https://user-images.githubusercontent.com/84282504/230923969-13c4197f-33ba-4126-8dd7-ea589a1e520c.png)

Second section : Starting at Line 2483 

![image](https://user-images.githubusercontent.com/84282504/230924255-0af60352-daed-41f0-b746-1b20929d8bc3.png)

Third Section : Starting at Line 2513

![image](https://user-images.githubusercontent.com/84282504/230924329-3ef1e16b-1b57-4e7e-99bf-0e73c11694ff.png)

## Weather Card

Out first card is the weather card(Line 23). Browser Mode is used in here. When you click the card weather card will appear. 

![image](https://user-images.githubusercontent.com/84282504/230924631-849e0d2b-53a6-4604-9fb5-6f64b1685a9f.png)

Browser Mode content starts at Line 41

Special Gifs used in the design are available at the download section of this project. For a weather integration you have multiple choices on Home Assistant. 

For the weather card you have to install Platinum weather card from hacs. 

Line 377 is the place of card template. If clauses used here for different weather conditions will be reflected to the outside border of the card.

![image](https://user-images.githubusercontent.com/84282504/230925243-a1fc5265-971a-411a-9b58-8486bfe2bd12.png)


Line 524 is the place where what to wear card exist. This card show random pictures for me to wear inside my home. The pictures are dynamic and changes according to the house temperature. 

The card also has browser Mode support. Browser Mode content starts at Line 537

![image](https://user-images.githubusercontent.com/84282504/230933423-7b6fe39e-6df9-48fa-b64a-770a44679ecc.png)

When tapped a browser window opens and you will see clothing advices just like in the picture. 

If you swipe down on the picture you will see your climate controls. 

Clothing advices can easily be edited to your like. 

![image](https://user-images.githubusercontent.com/84282504/230934981-c2c36560-24a1-4b33-863b-5a74954610f2.png)

As seen in the picture just edit the appropriate clothing picture which comes next to temperature degrees. 

Climate control page starts on Line 759. Just swipe down to reach that page from the main screen. I have 7 Trv controllers in my house and the page can only display 4 at a time, so I need an extra page and this page starts at Line 1044. 

The external part of the card also gives advces of clothing with the help of a template. 

![image](https://user-images.githubusercontent.com/84282504/230936493-78dc43fa-07ab-4e8a-9aa9-c4fa0420898e.png)

![image](https://user-images.githubusercontent.com/84282504/230940284-ee737dd3-4aef-40de-a929-ec1e73cf4fa3.png)

Fortu part are devices 

3 device have been added here but you can ofcourse add more options. 

![image](https://user-images.githubusercontent.com/84282504/230940432-140b6c21-f428-4805-ba14-72b1c5309a74.png)

The card here is also supported with browser mode. Content starts at Line 1357. Inside the browser app a swiper card is being used for transition between the cards. Stata images for heaters or Air conditions are liste. For example state change for water heater is at Line 1418 and the picture changes according to those states. 

![image](https://user-images.githubusercontent.com/84282504/230941066-36ccdd82-7cb9-4b1b-825c-b981d5e677ca.png)

Out 4.th card is birthday card. Here you will need some integrations ana template sensors. 

![image](https://user-images.githubusercontent.com/84282504/230944759-6626db9f-5f4a-4666-bbc5-0946b33e88cf.png)

The borwser card version shows the full calendar birthday data as seen in the picture. The upper text "Sonraki DG Bugün" means next birthday is today. This section will give you the time left to the next birthday. Before coming to that I will write down step by step to create a birthday card. 

1) Setup Google Calendar installation for Home Assistant. My card takes birthday data straight from Google Calendars. Alternatively you can also use other calendar integrations. 

Okay when Google Calendar is installed we are good to go. First of all make sure that people are recorded with their birthday data to Google Calendar. As an example today is the birthday of my friend Baran. When I go to contacts.google.com and find Baran person card I can see this:

![image](https://user-images.githubusercontent.com/84282504/230948501-26e59cb0-e5bf-4bc3-be8c-784062ef422f.png)








