**I. Introduction**

In the modern era, music listening has never failed to capture the public’s
attention. Specifically, there are more and more people prefer to listen to their
favorite songs online. Therefore, a streaming music application that produce
high-quality albums or songs from famous singers is a must for serving the
customers who love music. That is reason for the creation of this application.


**II. Requirement application features**

* [1. Notification & Broadcast Receiver]

![](https://user-images.githubusercontent.com/86276716/161102887-bb9885ae-04df-49ab-944c-157dd191ae95.png)

First , to read a channel notification, we have to read it in the file My Application and we write a function createNotificationChannel

![](https://user-images.githubusercontent.com/86276716/161103033-84cfed4a-c4e3-4e4b-b85b-3444fc32ca39.png)

Exspecially, we must declare class “ApplicationClass” in AndroidManifest if we want to use these class

![](https://user-images.githubusercontent.com/86276716/161103216-ee5d0c76-55b5-48ae-a045-f2fd9a87d595.png)

Second, we write a function showNotification to send a notification in file Activity_song to NotificationReceiver. Declare a object Notification and transmisson in attributes include show controls on lock screen even when user hides sensitive content, add media control button that invoke intents in the media service, apply the media style template

![](https://user-images.githubusercontent.com/86276716/161103276-5b4eb37f-8ea9-425d-a82f-f4123ef47351.png)

And then we show the notification

![](https://user-images.githubusercontent.com/86276716/161103356-715fbbf8-74c9-4f34-a879-622b779cdd86.png)

Third , we use BroadcastReceiver to receive the notification from showNotification function

![](https://user-images.githubusercontent.com/86276716/161103434-a4cdaacf-c224-4e80-b31e-a18aaff9336e.png)

And with file Manifest , we must declare file Receiver inclucde actions: Rewind, Play, Next

![](https://user-images.githubusercontent.com/86276716/161103524-3a1d0478-57ec-4e65-8aa4-23f1a4c355a2.png)

This is a notification when we run a file media music


* [2. Forceground service]

![](https://user-images.githubusercontent.com/86276716/161103671-141cad02-1cf9-453a-a455-5049504ca9d8.png)

First , we add the name, local song for list_songs from file directory ‘raw’ and the timer of song

![](https://user-images.githubusercontent.com/86276716/161103764-6a58b366-4c21-412f-b54b-315b5e82683a.png)

If we want to play music , we will declare MediaPlayer variable

![](https://user-images.githubusercontent.com/86276716/161103849-fe238903-f115-438e-8fcf-9a34733c3952.png)

We create a create function for playing media include transmission in the path of song , time playing, time end song and the timer of seekbar

![](https://user-images.githubusercontent.com/86276716/161103936-6dac2898-0f21-4737-a4e0-4b76029a435a.png)

This is we add the even when we click on a song to sing it and we will use create function is made for that


* [3. Layouts]

![](https://user-images.githubusercontent.com/86276716/161104074-253327c7-2512-465e-9a1e-3a234fc81c07.png)

![](https://user-images.githubusercontent.com/86276716/161104484-616dd039-c577-4435-8cce-f5a1e116aa55.png)


**III. CONCLUSION**

![](https://user-images.githubusercontent.com/86276716/161105142-e31cc20d-3b2c-438c-874f-6a66e188786d.png)

![](https://user-images.githubusercontent.com/86276716/161101900-88960d5e-394e-439f-9681-8eef5369bf92.png)



