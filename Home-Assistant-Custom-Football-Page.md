Welcome to my Home Assistant custom football page.

![](https://github.com/berkansezer77/home-assistant/blob/c111e672d4333209011adfc451f697bcc5d1cb99/pages/football/IMG_1449.PNG)



Before we start you need to install 3rd party tools from Hacs. 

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

Lets Start on go Step by Step....

1) You have to download and install all the necessary github add-ons listed above before we start. And also Google Calendar integration should be ready too. Here is a 2 good source from youtube to install Hacs and Google Calendar integration from youtube. 

[Hacs ](https://www.youtube.com/watch?v=zlaJrepZl2E)

[Google Calendars ](https://www.youtube.com/watch?v=NQH0c6YGQqY&t=932s)

Installation details for above github add-ons are specified on their page. 

2) If we are ready now go to  https://fixtur.es/en/premier-league and pickup your favorite teams. Add them and check from calendar.google.com to see if the match schedules has been added to your calendar or not. When they appear on your calendar you are good to go. You can also use other subscribed calendar sources for google calendar such as Sched Joules. Sched have apps on both Playstore and Appstore. You can install the app from the store and enroll to the calendar from the app. One of the advantages of Sched Joules is, besides the schedules it is also updating the match with details of scores, lineups, etc.. right after the event. 

3) Assuming you have selected your favorite teams and installed feedparser and list card now we can go to the next step. First of all we need to find rss feed for the teams you have selected. You can search online for that. You can also filter rss data from an rss source. It is very easy. 

Lets give an example of Cnet. It has an rss page listed into categories.

https://www.cnet.com/rss/

Lets say you want to track news but you want to filter for iPhone. All you have to do şs to use this site: 

https://siftrss.com/

![](https://github.com/berkansezer77/home-assistant/blob/71d7099564a0e05ae7bdc41c11e681250229aa89/pages/football/rssfilter.png)

Press enter and the new link will be your rss feed for iphone news from Cnet content. 

4) So we have our rss ready for the teams we want to display in our page. Now go back to Home Assistant. Go to the file editor. Choose configuration.yaml (or sensor.yaml ıf you have separated it). Copy and paste the below code and save. Restart Home Assistant. 

https://github.com/berkansezer77/home-assistant/blob/71d7099564a0e05ae7bdc41c11e681250229aa89/pages/football/template-sensor.yaml

This code contains the news for Turkish football team Beşiktaş. It is taking the rss feed from ahaber web site. The design is customised for list-card. Scan interval is set to 10 minutes which means it will update the news in every 10 minutes. 

So now we are ready for our rss feed. Remember, I have 4 teams listed on my page and 1 general news. So you need 5 rss feeds. Just like the one we crated the above code create 4 more into configuration.yaml or sensor.yaml file and save and restart home Assistant. 

Remember while writing to the configuration.yaml we named it as Besiktas on the second line. So after Home Assistant restart you can see a new sensor created sensor.besiktas in HA developer settings. To make sure that it was created go to developer tools and go to states. press Ctrl + F and search for sensor.besiktas(it the name I have given for an example if you have given it acmilan then search for sensor.acmilan)

![](https://github.com/berkansezer77/home-assistant/blob/ed241e7a0779ee196e0b5d42f977048ae0c16d24/pages/football/sensorbesiktas.png) 

If you see the news like in the above picture you are ready to go. 

5) Now we have to create input booleans to make the page dynamic and fully automatic.

Create 10 input booleans. 

![image](https://user-images.githubusercontent.com/84282504/185408416-868d4632-9227-4afd-b10a-030e1b105128.png)

