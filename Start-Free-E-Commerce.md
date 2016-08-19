# Start you e-commerce website in just 3 mint.

Here is an overview of **fdcart**, how to download and use, basic templates and examples, and more.

We need you 5 mint to do following settings. 

### Step 1 

You need to register yourself to http://fdpay.in 
After filling the very basic form you might have received email. 
Please use the same details to login to [fdpay](http://fdpay.in)

### Step 2 

You need to verify your mobile number to proceed further.
After login in first time you will be asked for mobile verification and update your custom url.

So follow the step and verify your mobile number (OTP based so keey your phone with you) and update your payment url.

### Step 3

Go to your profile section [My Profile](http://fdpay.in/#/profile)
You need to activate your seller account to start with your free ecommerce website.
This is once time task once done you will never be asked for the same, So do it fast .

### Step 4

As you case see your profile, Seller Token has been generated, it will look some thing like this. 

     `cRUXRuIvMgNfVLHtDLfVY9dU6KJ55V+Mo2bubmLXMQYji/VXkzG0ZJeLkUBw==`

Note: It is demo token for example, toke will be longer than this. This is required for e-commerce website.

### Step 5

Now you can start your own website and collect payment online.

for cart style we have written css so kindly include this code into head section of your html page.

     `<link rel="stylesheet" href="http://cdn.fdpay.in/scripts/v1/fd-cart.css">`

Note : Simply copy + paste above code. (like how we include any other css into html page.)


### Step 6 

As plugin is the extension of Jquery (extension of javascript by google) so we must need to include Jquery latest version before our plugin. 
If you already have included Jquery then kindly ignore the same.

     ` <script src="http://cdn.fdpay.in/scripts/v1/jquery.min.js"></script>`

     `<script src="http://cdn.fdpay.in/scripts/v1/fd-cart.js" id="fd-pay" fd-token="****your token goes here****"></script>`

Note: Kindly replace the "****your token goes here****" with your token "cRUXRuIvMgNfVLHtDLfVY9dU6KJ55V+Mo2bubmLXMQYji/VXkzG0ZJeLkUBw==", otherwise plugin won't be working properly.

Save your html page and run it on local. You will see cart on your page.

### Step 7 

Now it time to create products, Product is nothing but a button which should have few setting through which. you can simply manipulate your cart.

     ` <button class="fd-button" fd-id="SKU29" fd-price="50" fd-name="John Player Tees" fd-image="http://www.clker.com/cliparts/5/s/3/q/8/N/mobile-icon-md.png" fd-qty="1" fd-wt="200" fd-color="red" fd-size="xl" fd-description="Awesome Fabric feel smooth"> Add To Cart </button>`

Just copy paste the code and verify if your button appear and working or not.

### Point to remember for button. 
    
for every button, link or any tag if you want it to be working as product button please include `class="fd-button"`  and do add following properties to it.



