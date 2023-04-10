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

So I have Baran's birthday data and it also exist in Home Assistant now. 

![image](https://user-images.githubusercontent.com/84282504/230949066-81f3216e-8f7c-466f-b33c-657e834a8a6e.png)


Now I need to create a sensor to take the message from Google Calendar.  

```ruby
- platform: template
  sensors:
    dogum_gunleri:
      value_template: " {{state_attr('calendar.dogum_gunleri', 'message') }}"

```

After refreshing template entities in developers tools - yaml, a new sensor should appear as "sensor.dogum_gunleri" 

![image](https://user-images.githubusercontent.com/84282504/230949510-68206036-4ae1-45bd-9428-ff3159261d9b.png)


So now let's go back to the card. On line 1798 as I said there is a sensor which tells time left to the next birthday. This is a template sensor created in sensors.yaml

```ruby
- platform: template
  sensors:
    dogum_gunleri_kalan_sure:
      value_template: > 
        {% set midnight = now().replace(hour=0, minute=0, second=0, microsecond=0).timestamp() %}
        {% set event = as_timestamp(states.calendar.dogum_gunleri.attributes.start_time) %}
        {% set delta = ((event - midnight) // 86400) | int %}
        {% if delta == 0 %}
          Bugün
        {% elif delta == 1 %}
          Yarın
        {% elif delta == 2 %}
          2 gün sonra
        {% elif delta == 3 %}
          3 gün sonra
        {% elif delta == 4 %}
          4 gün sonra
        {% elif delta == 5 %}
          5 gün sonra
        {% elif delta == 6 %}
          6 gün sonra
        {% elif delta == 7 %}
          7 gün sonra
        {% elif delta == 8 %}
          8 gün sonra
        {% elif delta == 9 %}
          9 gün sonra
        {% elif delta == 10 %}
          10 gün sonra
        {% else %}
         Baya Var
        {% endif %}      

```

It will tell you the time until the next birthday. It will count until 10 and if there is more time then 10 days, in else cause it will write as "Baya Var" which means "a lot time remaning". So we have our new sensor of time and we use it on line 1799.

Now the boring part. We have already created a sensor named "sensor.dogum_gunleri". We take this message and use it in a state image like in Line 1893. Baran's birthday sensor message is tied with is picture. So the result when the day comes the card will display his pictures like this.

![image](https://user-images.githubusercontent.com/84282504/230950550-006adf5a-9124-4d59-914e-a32ac7608a2b.png)

You have to create birthdays for everyone you wish to see in the card. 

"                      Baran Alpay adlı kişinin doğum günü: /local/birthday"

the above line matches birthday message from the sensor we cretaed and the pciture of Baran. If the message coming from the sensor is like "Baran Alpay adlı kişinin doğum günü" it will display the picture. 

We also need atomic calendar integration from Hacs to access our calendar. We can specify specific calendar to display in the page. In my birthday card I have only displayed "birthday calendar" from Google Calendar.

If you also want to see the picture of the birthday owner at the card on the main screen you have to enter the template details as well.

![image](https://user-images.githubusercontent.com/84282504/230951469-44992163-38f6-443f-a870-04502c92eddc.png)

This section of the cards starts from line 2030

![image](https://user-images.githubusercontent.com/84282504/230951672-66eddc2b-d508-41ca-943a-688d2c9ffe5b.png)

As a last card we now have our calendar card. 

![image](https://user-images.githubusercontent.com/84282504/230951761-0428149d-2f7b-4e11-95ee-652d10af6d43.png)

There is an animated gif on the cover and the card itsel don't display any additional information in fron of the card. Instead all the contents are inside and are displayed again with the browser mode. Contents start at Line 2300. To display my calendar I used Atomic Calendar from Hacs again. This time, unlike the birthday card, I added all the calendars in this card.

![image](https://user-images.githubusercontent.com/84282504/230952217-7f9aeb87-ebfa-4127-a158-2b5daf47354b.png)

![image](https://user-images.githubusercontent.com/84282504/230952253-f2107b93-ae7c-4031-a576-e368c5da2099.png)

Finally on line 2483 and Line 2513 I have added my camera images so that with a swipe move I can display them in the middle of my Modern Dashboard setup.

![image](https://user-images.githubusercontent.com/84282504/230952462-dfc38015-a331-4822-b3ae-d2c3ea73837e.png)






![image](https://user-images.githubusercontent.com/84282504/230951439-cc5db55f-7744-4555-b279-395278ce2fe8.png)

![image](https://user-images.githubusercontent.com/84282504/230951425-67684757-d28a-4554-8a6c-816c991f5b21.png)



