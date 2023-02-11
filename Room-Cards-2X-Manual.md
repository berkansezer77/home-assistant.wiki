Okay let's start from the topbar. 

It has 2 sections.

First:

![image](https://user-images.githubusercontent.com/84282504/218223897-924e8dc1-9c6c-4df3-ab61-756ce04f55ce.png)

I used swipe cards in this section. First section contains information for house total temperature, total number of lights and house total lux. 

`      - type: custom:swipe-card
        slideToClickedSlide: false
        parameters:
          roundLengths: false
          effect: slide
          speed: 65
          spaceBetween: 20
          threshold: 7
          coverflowEffect:
            rotate: 80
            depth: 300
          autoHeight: false
          allowSlidePrev: true
          preventClicks: true
        spaceBetween: 8
        scrollbar: null
        hide: false
        snapOnRelease: false
        cards:
          - type: horizontal-stack
            cards:`