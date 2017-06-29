There are at least four places on SharePoint sites where users can encounter search box. Each of them may have different HTML layout and different CSS context so all of them should be tested independently. This article is only applicable to classic SharePoint Online, SharePoint 2016 and SharePoint 2013. The recommendations regarding branding and testing modern SharePoint Online pages will be developed later.
### Common Search Box
This element might look the easiest for testing because you can encounter it on almost each SharePoint page in top right corner:

![image](https://user-images.githubusercontent.com/11289124/27689789-05a3c5ae-5ce8-11e7-9e69-bc4bf4df9f81.png)

However, there is a catch that this control can be configured on the site in two different way, so you have to test your solution to support both of them properly.
#### Search Box with Drop Down Menu
With this type of behavior the search box is displayed with a small arrow button:

![image](https://user-images.githubusercontent.com/11289124/27691505-e492610e-5cec-11e7-9e9e-419f1dfc7602.png)

Using this button user can choose appropriate search scope:

![image](https://user-images.githubusercontent.com/11289124/27691336-63c413ec-5cec-11e7-91b6-a563d4b1869e.png)

#### Search Box without Drop Down Menu
This kind of behavior assumes that search box only shows the text edit box and search running button:

![image](https://user-images.githubusercontent.com/11289124/27692164-ae5c2c44-5cee-11e7-8cc6-c7d6268b917b.png)

#### Search Box Settings
In order to setup this behavior go to Site Settings > Search Settings and select the option you need to test:

![image](https://user-images.githubusercontent.com/11289124/27692371-3391c6d0-5cef-11e7-9fc3-f25f61362f09.png)

### List Search Box
You can find and test this special search box in any SharePoint on premise list:

![image](https://user-images.githubusercontent.com/11289124/27692709-10c0d5f0-5cf0-11e7-9ad0-490d18dbb20c.png)

### Search Box on a Site Search Page
This element can be found on the page that displays search results from the current site.

### Search Box on a Search Site Pages