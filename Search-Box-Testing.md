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
This element can be found on the page that displays search results from the current site ("This Site" search scope).

![image](https://user-images.githubusercontent.com/11289124/27697790-f454dca0-5cfd-11e7-9ed0-c0cb5ecb7d29.png)

This search box has a drop down so do not forget to test that it looks appropriately:

![image](https://user-images.githubusercontent.com/11289124/27697278-6c52739a-5cfc-11e7-84d1-b78c4e9e3c67.png)

### Search Box Web Part
This web part is a default area of each Search Center. On top of that it can be also added manually onto any SharePoint page in order to fulfill functional requirements. So it is important to thoroughly test how it get along with your look and feel customizations.
Similarly to common search box it can either show or not show the scope drop down list:

![image](https://user-images.githubusercontent.com/11289124/27698922-45957a7c-5d01-11e7-8401-98546c2eeec6.png)

![image](https://user-images.githubusercontent.com/11289124/27699041-a4953f12-5d01-11e7-947b-d51e0cda5f92.png)

![image](https://user-images.githubusercontent.com/11289124/27699079-cb9a544e-5d01-11e7-9c46-e7e9d695578c.png)

You can configure this web part for one or the other behavior:

![image](https://user-images.githubusercontent.com/11289124/27698786-cb098d66-5d00-11e7-8403-d41ff2e1e864.png)

