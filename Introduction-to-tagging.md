# Introduction to BBDGG tagging

## What is tagging?

Tagging is a feature created by chat user Sweetie_Belle which has been ported to BBDGG. It is used to change the color of usernames in chat to easily identify chatters at a glance.

![Before tagging](http://i.imgur.com/LlDQzvn.png)
![After tagging](http://i.imgur.com/xDaeSRt.png)

_In this example I have tagged myself orange_

### Commands

* `/tag username color` Add color tag for the user
* `/untag username` Remove color tag from the user
* `/tag` Display all users you currently have tagged
* `/tag username` Display the current color the user is tagged

## How do I tag someone?

You can either tag with a common HTML color tag like red,blue,green or use a HEX for an HTML color code of your choice

`/tag username color` or `/tag username #FF3333`

## How do I remove a tag?

Tags can be removed from users using the /untag command.

`/untag username`

If you'd like to remove or backup all your tags you can access the JSON they are stored in under the advanced menu.

![Advanced menu](http://i.imgur.com/m4B5y8X.png)
![Tagged users JSON](http://i.imgur.com/2xq1Rm8.png)

An empty list of tags must always have `{}` in the Tagged users and colors box. It is possible to break tagging functionality currently in 1.4.7 if you do not have these two brackets in the box.


