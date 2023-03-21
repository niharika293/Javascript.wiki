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








