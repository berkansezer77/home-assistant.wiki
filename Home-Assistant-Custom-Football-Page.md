Welcome to my Home Assistant custom football page.

![](https://github.com/berkansezer77/home-assistant/blob/c111e672d4333209011adfc451f697bcc5d1cb99/pages/football/IMG_1449.PNG)



Before we start you need to install some 3rd party tools from Hacs. 

So what we need is : 

- Card Mod: https://github.com/thomasloven/lovelace-card-mod
- Layout Card: https://github.com/thomasloven/lovelace-layout-card
- Banner Card: https://github.com/nervetattoo/banner-card
- Stack in Card - https://github.com/custom-cards/stack-in-card
- Mushroom Cards: https://github.com/piitaya/lovelace-mushroom
- Atomic Calendar Revive: https://github.com/totaldebug/atomic-calendar-revive
- List Card: https://github.com/iantrich/list-card
- Feedparser: https://github.com/custom-components/feedparser

You will also need some integrations: 
- Google Calendar Integration: https://www.home-assistant.io/integrations/google/
- Schedules for football teams: https://fixtur.es/en/premier-league

After installing lets start and go step by step....

1) Remember!... You have to download and install all the necessary github add-ons listed above and also Google Calendar integration should be ready too. Below are two videos about how to install hacs and Google Calendars to HA, from youtube.

[Hacs ](https://www.youtube.com/watch?v=zlaJrepZl2E)

[Google Calendars ](https://www.youtube.com/watch?v=NQH0c6YGQqY&t=932s)

Installation details for above github add-ons are specified on their page. 

2) If you are to go now surf to https://fixtur.es/en/premier-league and pickup your favorite teams. Add them and check from calendar.google.com to see if the match schedules has been added to your calendar or not. If they appear on your calendar you are good to go. 

![](https://github.com/berkansezer77/home-assistant/blob/6092d30ed35939a23fce12f5dad49bf1befdcacb/pages/football/googlecalendar.png)

You can also use other subscribed calendar sources for google calendar such as Sched Joules. Sched have apps on both Playstore and Appstore. You can install the app and enroll to the calendar of any team you like within the app. One of the advantages of Sched Joules is, besides the schedules it is also updating the match with details of scores, lineups, etc.. right after the event. 

3) Assuming you have selected your favorite teams and already installed Feedparser and List card, now we can go to the next step. First of all, we need to find rss feed for our chosen teams. You can search online for that. You can also filter rss data from an rss source. It is very easy. 

Lets give an example of Cnet. It has an rss page listed into categories.

https://www.cnet.com/rss/

Lets say you want to track "News" but you only want updates regarding iPhone. All you have to do is to use this site: 

https://siftrss.com/

![](https://github.com/berkansezer77/home-assistant/blob/71d7099564a0e05ae7bdc41c11e681250229aa89/pages/football/rssfilter.png)

Press enter and the new link will be your rss feed for iphone news from Cnet content. 

4) So we have our rss ready for the teams we want to display in our page. Now go back to Home Assistant. Go to the file editor. Choose configuration.yaml (or sensor.yaml if you have separated it). Copy and paste the below code and save. Restart Home Assistant. 

https://github.com/berkansezer77/home-assistant/blob/71d7099564a0e05ae7bdc41c11e681250229aa89/pages/football/template-sensor.yaml

This code contains the news for Turkish football team Beşiktaş. It is taking the rss feed from "Ahaber" web site. The design is customised for the list-card. Scan interval is set to 10 minutes which means it will update the news in every 10 minutes. 

So now we are ready for our rss feed. Remember, I have 4 teams listed on my page and 1 general news. So you need 5 rss feeds. Just like the one we created with the above code, create 4 more into configuration.yaml or sensor.yaml file then save and restart home Assistant. 

Remember while writing to the configuration.yaml I named it as "Besiktas" on the second line. When Home Assistant restarts you can now see a new sensor created with the name "sensor.besiktas", in HA developer settings. To make sure that it was created go to the developer tools and go to states, press Ctrl + F and search for sensor.besiktas(This is the manual name I have given to the sensor. If you want a different one just name it as you wish, maybe like : sensor.acmilan)

![](https://github.com/berkansezer77/home-assistant/blob/ed241e7a0779ee196e0b5d42f977048ae0c16d24/pages/football/sensorbesiktas.png) 

If you see the sensor details shown like in the above picture you are ready to go. This means that the sensor is picking up the details from the rss and bringing it up to HA succesfully.  

5) Now we have to create input booleans to make the page dynamic and fully automatic.

Create 10 input booleans. 

- input_boolean.besiktas
- input_boolean.fenerbahce
- input_boolean.galatasaray
- input_boolean.trabzonspor 
- input_boolean.futbol_haber
- input_boolean.news_chip_haber
- input_boolean.news_chip_besiktas
- input_boolean.news_chip_fenerbahce
- input_boolean.news_chip_galatasaray 
- input_boolean.news_chip_trabzonspor 
- input_boolean.news_chip_all

To create Booleans go to settings> devices and services> helpers. Then press "Create Helper" and choose toggle. Name it anything you like. If you follow my code and want it to work straight, copy and paste the boolean names I created above.

6) Now the page should start to function. Copy and paste below code into an empty page. 

[Football.yaml](https://github.com/berkansezer77/home-assistant/blob/main/pages/football/football.yaml)

7) The code has some Turkish names. You can rename those with anything you like.

8) If you have carefully followed recent steps and done the procedures correctly now the page should appear and the chips should navigate to the related parts. But for now it is not dynamic. To make it dynamic we neeed to add some automations. But before that I would like to give a brief explanation to the code that I created.

As you can see I have 4 teams and 1 general news booleans. But total number of Booleans are 11. This is because I have two separate functions in the code. First section is dynamic. Whichever team has a match, only the information of that team is displayed on the screen. For example If Beşiktaş has a match, only Beşiktaş related content is displayed on the page. If none of the teams above has a match day which means it is an empty day, then only general football news is displayed. The first  898 line of code includes the dynamic structure. It is controlled with boolean "input_boolean.news_chip_all". If this boolean is off it means the structure is dynamic and everything is displayed automatically. 

To have an option to see the teams pages manually I also created another section of codes starting from line 898. This time "input_boolean.news_chip_all" becomes active.

![](https://github.com/berkansezer77/home-assistant/blob/aa716e5b63b51fe2bab56821f6da78e2a1787f77/pages/football/Ekran%20Resmi%202022-08-18%2017.15.12.png)

Becoming active means it will end the dynamic structure and everything will now be listed manually. When chips ara pressed It highlights and colorise the corresponding data. The pictures here are dynamic as well. The picture data comes from the last published rss feed. 

When any of these chips are pressed at the background it activates a 2 minutes timer. When the timer period ends the all chip will have "Off" status again and the dynamic structure will become active. You can extend this period by pressing any other chips. This will gain you another 2 minutes of time. If you do nothing, everything will reset to the dynamic structure after the end of the timer period.  

To create a timer you need to go to settings> devices and services> helpers. Then press "Create Helper" and choose timer. Name it anything you like and choose duration.

When the 2 minute timer finishes and the dynamic pages comes back, the chips will be greyed out : meaning the screen is on automatic mode. It will change according to the teams schedule. So in total they are 4 teams and 1 general news on the screen but only 1 is displayed and everything is fully controllable.

This structure is basically maintained with automations. 

![](https://github.com/berkansezer77/home-assistant/blob/8ec2abaca9a99a7f8f65785258ba0ec3bef68d89/pages/football/chipsall.png)


Automations and all the necessary codes can be found here: Just copy and paste them. 

[Codes](https://github.com/berkansezer77/home-assistant/tree/main/pages/football)

_**Tips & Tricks:**_

- Using a background picture is completely up to your choice. You can find the wallpaper I used in the code section. 

![](https://github.com/berkansezer77/home-assistant/blob/d98963bc6506fd32c98d2adcbeab5864d6d3f63a/pages/football/background-image-code.png)

If you do not want to use it just remove the line at the very bottom of the code and replace it with:  

`background: rgba(var(--rgb-primary-background-color), 0.1);`

- With the latest Home Assistant iOS update you can now remove statusbar. To do that go to companion settings of the iOS app, go to general and activate "Full Screen". I also advise you to install "Kiosk Mode". This mode disables the sidebar and topbar of Home Assistant. You can activate it with a single boolean. With Full screen mode and Kiosk used together, your football page can look like a complete full screen seperate app. 

[Kiosk Mode ](https://github.com/maykar/kiosk-mode)

- One nice cool trick is to open the links within Home Assistant and turning them to a clean readable format. Safari on iOS has a "Reader View" mode which turns complex web pages into a perfectly organized, ad-free readable format. You can use that mode to read your RSS feed without leaving Home Assistant. 

1) Open your iOS companion app. Go to settings>companion app>general. From there click on "Open Links" and choose "Apple Safari (within app)". Now all the links will open a new window without leaving Home Assistant. 

2) Click any link on your Football Page a new window will open within HA. Press the reader icon on the upper right corner of the screen as shown in the picture.

![IMG_1469](https://user-images.githubusercontent.com/84282504/185707859-da7f3668-8670-4a8f-ba19-9ee8db5932dc.jpg)

The outcome will be an easy mode to read page contents without adds. Much better then reading a website.

![IMG_1470](https://user-images.githubusercontent.com/84282504/185707979-b2396f08-3252-44d8-b2f4-484b460d7a07.PNG)



