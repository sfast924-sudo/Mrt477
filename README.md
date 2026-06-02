<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>UPI Payment</title>
<style>
body{
    font-family: Arial, sans-serif;
    background:#f5f5f5;
}
.card{
    max-width:400px;
    margin:30px auto;
    background:#fff;
    padding:20px;
    border-radius:12px;
    box-shadow:0 0 10px rgba(0,0,0,.1);
}
.btn{
    display:block;
    text-align:center;
    background:#0066ff;
    color:white;
    padding:12px;
    text-decoration:none;
    border-radius:8px;
    margin-top:15px;
}
input{
    width:100%;
    padding:10px;
    margin-top:10px;
}
</style>
</head>
<body>

<div class="card">
    <h2>Payment</h2>

    <p><b>Amount:</b> ₹3500</p>

    <p><b>UPI ID:</b> yourupi@okaxis</p>

    <a class="btn"
       href="upi://pay?pa=yourupi@okaxis&pn=YourName&am=3500&cu=INR">
       Pay Now
    </a>

    <input type="text" placeholder="Enter UTR Number">

    <a class="btn" href="#">
        Submit UTR
    </a>
</div>

</body>
</html>
