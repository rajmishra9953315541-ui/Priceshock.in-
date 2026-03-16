<!DOCTYPE html>
<html>
<head>

<title>PriceShock</title>

<style>

body{
font-family:Arial;
margin:0;
background:#f2f2f2;
}

header{
background:black;
color:white;
padding:15px;
display:flex;
justify-content:space-between;
align-items:center;
}

header input{
padding:8px;
width:200px;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
padding:20px;
}

.product{
background:white;
padding:15px;
border-radius:10px;
text-align:center;
}

button{
background:red;
color:white;
border:none;
padding:10px;
cursor:pointer;
margin-top:5px;
}

.cartBox{
position:fixed;
right:0;
top:0;
background:white;
width:250px;
height:100%;
border-left:1px solid #ccc;
padding:10px;
overflow:auto;
}

.admin{
padding:20px;
background:white;
margin:20px;
border-radius:10px;
}

</style>

</head>

<body>

<header>

<h1>PriceShock</h1>

<input id="search" placeholder="Search product">

<button onclick="toggleCart()">Cart 🛒</button>

</header>

<h2 style="padding-left:20px;">Products</h2>

<div id="products" class="products"></div>

<div id="cartBox" class="cartBox" style="display:none">
<h2>Cart</h2>
<div id="cartItems"></div>
</div>

<div class="admin">

<h2>Admin - Add Product</h2>

<input id="name" placeholder="Product name"><br><br>

<input id="price" placeholder="Price"><br><br>

<input id="image" placeholder="Image URL"><br><br>

<button onclick="addProduct()">Add Product</button>

</div>

<script>

let products=[
{name:"iPhone 15",price:79999,image:"https://via.placeholder.com/150"},
{name:"Beauty Cream",price:499,image:"https://via.placeholder.com/150"},
{name:"Laptop",price:55000,image:"https://via.placeholder.com/150"}
]

let cart=[]

function showProducts(){

let html=""

products.forEach((p,i)=>{

html+=`
<div class="product">

<img src="${p.image}" width="150">

<h3>${p.name}</h3>

<p>₹${p.price}</p>

<button onclick="addToCart(${i})">Add to Cart</button>

</div>
`

})

document.getElementById("products").innerHTML=html

}

function addToCart(i){

cart.push(products[i])

showCart()

alert("Added to cart")

}

function showCart(){

let html=""

cart.forEach(item=>{

html+=`<p>${item.name} - ₹${item.price}</p>`

})

document.getElementById("cartItems").innerHTML=html

}

function toggleCart(){

let box=document.getElementById("cartBox")

box.style.display = box.style.display=="none"?"block":"none"

}

function addProduct(){

let name=document.getElementById("name").value

let price=document.getElementById("price").value

let image=document.getElementById("image").value

products.push({name,price,image})

showProducts()

alert("Product Added")

}

showProducts()

</script>

</body>
</html>
priceshock.html
