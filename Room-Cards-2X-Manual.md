Okay let's start from the topbar. 

It has 2 sections.

First:

![image](https://user-images.githubusercontent.com/84282504/218223897-924e8dc1-9c6c-4df3-ab61-756ce04f55ce.png)

I used swipe cards in this section. First section contains information for house total temperature, total number of lights and house total lux. 

![image](https://user-images.githubusercontent.com/84282504/218224674-c59b0536-f462-4f1e-be49-9b3c6bd2979a.png)

The first one is total devices that are at "On" status. To get the total number for the whole house we need to create a sensor for that. 

```ruby
- platform: template
  sensors:
    ev_genel_cihazlar:
      value_template: >-
        {% set lights = ['light.all_house_lights',],
        ['switch.all_house_switches',],['switch.termosifon_plug',],['input_boolean.bedroom_klima',]
        %} {{ expand(lights) | selectattr('state','eq','on') | list |
        count }}   
```

This code has 4 parts
- light.all_house_lights : All the smart light bulbs in my house. 
- switch.all_house_switches: All smart switches in my house. 
- switch.termosifon_plug : My Water heater.
- input_boolean.bedroom_klima: My Bedroom airconditioner.

As you can see I have 2 separate devices besides my lights and switches which ise my water heater and airconditioner. So I also added them. If you only want lights and switches to be counted then you can remove them. 

```ruby
- platform: template
  sensors:
    ev_genel_cihazlar:
      value_template: >-
        {% set lights = ['light.all_house_lights',],
        ['switch.all_house_switches',],
        %} {{ expand(lights) | selectattr('state','eq','on') | list |
        count }}   
```

