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

To create Booleans go to settings> devices and services> helpers. Then press "Create Helper" and choose toggle. Name it anything you like. If you follow my code and want it to work straight copy paste the boolean names I created which is listed above.

6) Copy and paste below code into an empty page. 

[Football.yaml](https://github.com/berkansezer77/home-assistant/blob/main/pages/football/football.yaml)

7) Now you are ready to go. The code has some Turkish names. You can rename those with anything you like.

8) Until now the page should appear and the chips should navigate to the related parts. But for now it is not dynamic. To make it dynamic we neeed to add some automations. But before that I would like to give a brief explanation to the code I created.

As you can see we have 4 teams and 1 news booleans. But in total I have 11 booleans. This is because I have two separate functions in the code. First one is dynamic. Who ever has match day the page only displays its schedule and news. For example if Beşiktaş is playing with another team on that day the page will only show Beşiktaş schedule and news. If none of the teams above has a match day which means it is an empty day then only general football news is displayed. The first  898 line of code includes this dynamic structure. It is controlled with boolean "input_boolean.news_chip_all". If this boolean is off it means the structure is dynamic and everything is displayed automatically. As again any team who has a match day is displayed. 

but I want I may want to see the team pages individually. So I created another line of codes for that starting from 898. This time "input_boolean.news_chip_all" is on which means whenever I press the above chips:

![](https://github.com/berkansezer77/home-assistant/blob/aa716e5b63b51fe2bab56821f6da78e2a1787f77/pages/football/Ekran%20Resmi%202022-08-18%2017.15.12.png)

It then bring the team news and schedule in front. It also highlights the chip of the selected team. The pictures here are dynamic as well. It takes the pciture from the last published rss feed. When any of these chips are pressed at the background it activates a timer of 2minutes and after that period ends it goes back to the first section (who has match day) automatically. If you click another chip in this section to read more news of another team then the timer restarts as of 2 minutes. You can extend this time period. 

To create a timer you need to go to settings> devices and services> helpers. Then press "Create Helper" and choose timer. Name it and choose duration.

When the 2 minute timer finishes and page goes back to automaticall structure the chips grey out meaning the screen is automatic not manuel. It changes according to the teams schedule. So they are 4 teams and 1 general news on the screen but only 1 is displayed and it is fully controllable to navigate between them.

On the background basically "input_boolean.news_chip_all" controls the structure. When it is off the page turns into dynamic structure. When any of the chips above is pressed this chp_all boolean turns on. It means the second manual page is activated. With the 2 minute timer it becomes "Off" and auto mode is "On" again. This structure is basically maintained with automations. 

![](https://github.com/berkansezer77/home-assistant/blob/8ec2abaca9a99a7f8f65785258ba0ec3bef68d89/pages/football/chipsall.png)


Automations and all the necessary code can be found here:

[Codes](https://github.com/berkansezer77/home-assistant/tree/main/pages/football)

