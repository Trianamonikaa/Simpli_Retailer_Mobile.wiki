# Welcome to Simpli Retailer Mobile 

## How to install this app?
1. react-native init Simpli_Retailer_Mobile / Clone this project (you can use Sourcetree or another tools)
2. cd .\Frontend\
3. npm install
4. react-native run-android

## This project have some ability
1. You can choose one of the products that you like to put in your basket.
2. This project will calculate the price automatically and you can see the price underneath the screen.
3. You can fill the form in accordance with the customer want to pay.
4. After the transaction have been finished, you can choose **"Bayar"** button to finish the transaction

## How to use this app?
1. For the first you install this project, the first page that you'll see is a 'Order' page
from there you can see 'Search' icon for search the product, and there's a menu icon so you can choose what page do you want to go.
* when you choose search icon, you will see there are so many product that you can add to the the order list by click the name of the product
* when you choose menu icon, you will see some menu that will bring you to the page that you want to go to
2. You put one product from Keranjang Page to Order page,

   When you shift to the right, you'll see **"Info"** icon, and when you click that you will see the detail of the product
   when you shift to the left, you'll see **"Trash"** icon, that will delete the row of the product
2. After you already put all of the product to your order list, you can see total price underneath the screen, and when you choose that button, you will go to the 'Halaman Bayar' page and you can see that there are some form that you can input how much money that customer give you to pay the order.
3. After all of the transaction have been finished, you can choose 'Bayar' Button. After that, your transaction have been created in your history.
4. When you choose menu 'Produk', you will see list of product and when you choose one of them, you'll see detail of the product that you choose.
5. When you choose menu 'Riwayat', you will see some history that ever created 


### Problems?
1. When i want to install react-native-camera, there are some error which one is 'Undefined is not an object(evaluating 'CameraManager.Aspect')'
2. when you install a new package,sometimes it makes your project have some troubles
3. Don't forget to put semicolon(;) after you finish your code so you can know which row that have a problem when you run your project

### When you get error like app-local-debug-apk
1. delete your node_modules
2. clean your cache : "npm cache clean"
3. npm install
4. run your project : "react-native run-android"

Another way to solve the problem

5. Read line of code one by one , maybe there's a reason why you cannot run your app
6. Ask people who knows about react native and search in stackoverflow.

## There are several ways to install some packages
1. When you want to use search function, you can use this way 

npm install react-native-search-filter 

### When you want to delete list from array,
you can use _splice(secId, 1)_

where secId means your section and 1 for how many row that you want to delete

### what different from AsynStorage and setstate ?
**AsynStorage**

You can use this for all of your page, you can set in one page and get it in another page

**SetState**

You can use this for one page
but, when you want to use this, you must edit the value first before you state the value in your page