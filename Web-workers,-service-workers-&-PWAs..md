https://www.youtube.com/watch?v=wx4lQNGTf1s

![image](https://user-images.githubusercontent.com/40358458/226533940-24e71517-efd8-440e-80d3-1dc962bc0665.png)

This kind of popup is very familiar, this happens as the event loop in the browser gets stuck.

![image](https://user-images.githubusercontent.com/40358458/226534261-de363fb6-987a-49eb-bc42-72857510b791.png)

Web workers -

![image](https://user-images.githubusercontent.com/40358458/226534356-e6bed8ab-8829-43ac-9277-56b2de3f3972.png)

Things that can be passed in a web worker -
  - Copy of a DOM element as it doesn't have access of the DOM itself. You can't use JS or jquery with it.
  - You can load other scripts - eg. lodash & other libraries etc. 
  - any JS object but avoid sending the reference as it may hamper the performance of app, it's equivalent or stringified version can be passed. 

Example - Every 2 seconds, calculate fibonacci & send to main thread.

![image](https://user-images.githubusercontent.com/40358458/226587546-93e7176c-faab-4ee9-b824-0e08643bea8e.png)

Conclusion - web workers 

![image](https://user-images.githubusercontent.com/40358458/226587946-3cf87cba-783d-4dd9-8229-c5106a60caaf.png)

Service workers - 

![image](https://user-images.githubusercontent.com/40358458/226588724-a8a0e195-9586-4ba7-9977-2d6a06c635eb.png)

Proxy - [ A substitute who stands in for or represents other].

It helps prevent an attacker from invading a private network and is one of several tools used to build a firewall.

The word proxy means "to act on behalf of another," and a proxy server acts on behalf of the user. All requests to the Internet go to the proxy server first, which evaluates the request and forwards it to the Internet. Likewise, responses come back to the proxy server and then to the user.

![image](https://user-images.githubusercontent.com/40358458/226588863-7bcfb247-49bd-4fcf-8fed-21105cf4ad93.png)

On the internet, whenever hitting the server, proxy comes into the picture. Client never directly hits the server, it finds some access point thru our wifi & then reaches the server, with a proxy.

![image](https://user-images.githubusercontent.com/40358458/226589320-c74fd999-4f76-4c29-99a7-bed81169e4cf.png)

Caching proxy -

![image](https://user-images.githubusercontent.com/40358458/226589398-eb341a9d-3b63-48e3-a654-90a207534e31.png)

Offline web app / PWA -

If you wanna make an offline web app, then u can use PWA ; here the service worker acts like a proxy. It edits responses in your page's network requests. 
Happens in the browser, if you've got a cache, even when there's no internet connection, you can still make network requests based upon the cached data.

![image](https://user-images.githubusercontent.com/40358458/226590563-9a67f2ba-0943-4fc6-9fbf-0138efb953aa.png)

Service workers also have an installation life cycle. 

![image](https://user-images.githubusercontent.com/40358458/226605200-61745c57-2345-451a-abdd-c4e1a3ec4afc.png)

![image](https://user-images.githubusercontent.com/40358458/226605710-47279f93-ffe3-4a8a-8a0c-61db3b634514.png)

Example - service worker

![image](https://user-images.githubusercontent.com/40358458/226607965-883574c1-70c0-412c-9d72-956d2c2fac71.png)

Service worker's javascript -

![image](https://user-images.githubusercontent.com/40358458/226608365-503c7678-e402-42c3-9cc2-9802e6a21c45.png)

![image](https://user-images.githubusercontent.com/40358458/226608619-fe0b8d9b-7922-48f9-8cf2-09d80f889edf.png)


PWAs - 













