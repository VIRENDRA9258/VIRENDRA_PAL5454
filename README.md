<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Virendra Pal Portfolio</title>

<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">

<style>
body{
background:#0f172a;
overflow-x:hidden;
color:white;
}

.cursor{
position:fixed;
width:20px;
height:20px;
border-radius:50%;
background:#38bdf8;
pointer-events:none;
transform:translate(-50%,-50%);
box-shadow:0 0 20px #38bdf8;
z-index:9999;
}

.glow{
animation: glow 3s infinite alternate;
}

@keyframes glow{
from{
text-shadow:0 0 10px #38bdf8;
}
to{
text-shadow:0 0 30px #38bdf8;
}
}

.floating{
animation: float 4s ease-in-out infinite;
}

@keyframes float{
0%{transform:translateY(0px);}
50%{transform:translateY(-20px);}
100%{transform:translateY(0px);}
}
</style>
</head>

<body>

<div class="cursor" id="cursor"></div>

<section class="min-h-screen flex flex-col justify-center items-center text-center">

<img src="profile.jpg"
class="w-48 h-48 rounded-full border-4 border-cyan-400 floating">

<h1 class="text-6xl font-bold mt-6 glow">
Virendra Pal
</h1>

<h2 class="text-2xl text-cyan-400 mt-4">
MIS Executive | Data Analyst
</h2>

<p class="max-w-2xl mt-6 text-gray-300">
Detail-oriented MIS Executive with expertise in Advanced Excel,
Power BI, SQL and Data Analytics.
</p>

<div class="mt-8">
<a href="resume.pdf"
class="bg-cyan-500 px-6 py-3 rounded-lg hover:bg-cyan-600">
Download Resume
</a>
</div>

</section>

<section class="py-20 px-10">

<h2 class="text-4xl font-bold text-center mb-10">
Skills
</h2>

<div class="grid md:grid-cols-4 gap-6">

<div class="bg-slate-800 p-6 rounded-xl">Excel</div>
<div class="bg-slate-800 p-6 rounded-xl">Power BI</div>
<div class="bg-slate-800 p-6 rounded-xl">SQL Server</div>
<div class="bg-slate-800 p-6 rounded-xl">Python</div>
<div class="bg-slate-800 p-6 rounded-xl">Google Sheets</div>
<div class="bg-slate-800 p-6 rounded-xl">Google Forms</div>
<div class="bg-slate-800 p-6 rounded-xl">MIS Reporting</div>
<div class="bg-slate-800 p-6 rounded-xl">Dashboard Reporting</div>

</div>

</section>

<section class="py-20 px-10">

<h2 class="text-4xl font-bold text-center mb-10">
Experience
</h2>

<div class="max-w-4xl mx-auto">

<div class="bg-slate-800 p-6 rounded-xl mb-6">
<h3 class="text-2xl font-bold text-cyan-400">
MIS Executive
</h3>
<p>Mahindra Mosaram Enterprises Ltd.</p>
<p>2024 - Present</p>
</div>

<div class="bg-slate-800 p-6 rounded-xl">
<h3 class="text-2xl font-bold text-cyan-400">
Inside Sales Representative
</h3>
<p>Kipps Sweets</p>
<p>2022 - 2023</p>
</div>

</div>

</section>

<section class="py-20">

<h2 class="text-4xl font-bold text-center mb-10">
Projects
</h2>

<div class="grid md:grid-cols-3 gap-8 px-10">

<div class="bg-slate-800 p-6 rounded-xl">
<h3>Sales Dashboard</h3>
<p>Power BI Dashboard for Sales Analysis</p>
</div>

<div class="bg-slate-800 p-6 rounded-xl">
<h3>HR Leave Tracker</h3>
<p>Excel Leave Management System</p>
</div>

<div class="bg-slate-800 p-6 rounded-xl">
<h3>MIS Reporting Tool</h3>
<p>Automated Excel Reporting Solution</p>
</div>

</div>

</section>

<section class="text-center py-20">

<h2 class="text-4xl font-bold mb-6">
Contact
</h2>

<p>📞 9258902744</p>
<p>📧 virendra.palbly123@gmail.com</p>
<p>📍 Bareilly, Uttar Pradesh</p>

</section>

<script>
const cursor=document.getElementById("cursor");

document.addEventListener("mousemove",(e)=>{
cursor.style.left=e.clientX+"px";
cursor.style.top=e.clientY+"px";
});
</script>

</body>
</html>
