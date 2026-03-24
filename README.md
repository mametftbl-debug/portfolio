<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>3D Particle Sphere</title>

<style>
body{
margin:0;
background:black;
overflow:hidden;
font-family:Arial;
}

canvas{
display:block;
}

input{
position:fixed;
bottom:80px;
left:50%;
transform:translateX(-50%);
padding:14px 22px;
border:none;
outline:none;
border-radius:30px;
font-size:18px;
width:300px;
max-width:80vw;
text-align:center;
background:rgba(255,255,255,0.1);
color:white;
backdrop-filter:blur(6px);
}

input::placeholder{
color:rgba(255,255,255,0.5);
}
</style>
</head>

<body>

<canvas id="canvas"></canvas>
<input id="textInput" placeholder="write something">

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const input = document.getElementById("textInput");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let mouse = {x:null,y:null,radius:100};

window.addEventListener("mousemove",(e)=>{
mouse.x = e.clientX;
mouse.y = e.clientY;
});

window.addEventListener("mouseleave",()=>{
mouse.x = null;
mouse.y = null;
});

canvas.addEventListener("touchmove",(e)=>{
const touch = e.touches[0];
mouse.x = touch.clientX;
mouse.y = touch.clientY;
},{passive:true});

canvas.addEventListener("touchstart",(e)=>{
const touch = e.touches[0];
mouse.x = touch.clientX;
mouse.y = touch.clientY;
},{passive:true});

canvas.addEventListener("touchend",()=>{
mouse.x = null;
mouse.y = null;
});

let particles=[];
let rotationSpeed=0.001;
let mode="sphere";

const sphereRadius=180;
const focalLength=500;

class Particle{

constructor(){

this.baseX=0;
this.baseY=0;
this.baseZ=0;

this.x=(Math.random()-0.5)*2000;
this.y=(Math.random()-0.5)*2000;
this.z=(Math.random()-0.5)*2000;

this.offsetX=0;
this.offsetY=0;

this.size=2;

this.vx=0;
this.vy=0;
this.vz=0;

}

updateRotation(angle){

let targetX,targetY,targetZ;

if(mode==="sphere"){

const cos=Math.cos(angle);
const sin=Math.sin(angle);

targetX=this.baseX*cos-this.baseZ*sin;
targetZ=this.baseX*sin+this.baseZ*cos;
targetY=this.baseY;

}else{

targetX=this.baseX;
targetY=this.baseY;
targetZ=this.baseZ;

}

this.x+=(targetX-this.x)*0.03;
this.y+=(targetY-this.y)*0.03;
this.z+=(targetZ-this.z)*0.03;

this.x+=this.vx;
this.y+=this.vy;
this.z+=this.vz;

this.vx*=0.9;
this.vy*=0.9;
this.vz*=0.9;

}

interact(screenX,screenY){

if(mouse.x===null)return;

const dx=mouse.x-screenX;
const dy=mouse.y-screenY;

const distance=Math.sqrt(dx*dx+dy*dy);

if(distance<mouse.radius && distance>0.001){

const force=(mouse.radius-distance)/mouse.radius;

const dirX=dx/distance;
const dirY=dy/distance;

this.offsetX+=(-dirX*force*40-this.offsetX)*0.2;
this.offsetY+=(-dirY*force*40-this.offsetY)*0.2;

}else{

this.offsetX+=(0-this.offsetX)*0.03;
this.offsetY+=(0-this.offsetY)*0.03;
}

}

explode(cx,cy){

const perspective=focalLength/(focalLength+this.z);
const screenX=this.x*perspective+canvas.width/2;
const screenY=this.y*perspective+canvas.height/2;

const dx=screenX-cx;
const dy=screenY-cy;

const distance=Math.sqrt(dx*dx+dy*dy);
const radius=180;

if(distance<radius){

const force=(radius-distance)/radius;

const dirX=dx/(distance||1);
const dirY=dy/(distance||1);

this.vx+=dirX*force*20;
this.vy+=dirY*force*20;
this.vz+=(Math.random()-0.5)*20;

}

}

draw(){

const perspective=focalLength/(focalLength+this.z);

const screenX=this.x*perspective+canvas.width/2;
const screenY=this.y*perspective+canvas.height/2;

this.interact(screenX,screenY);

const finalX=screenX+this.offsetX;
const finalY=screenY+this.offsetY;

const size=Math.max(0.8,this.size*perspective);

ctx.beginPath();
ctx.fillStyle=input.value.trim().toLowerCase()==="rumeysa" ? "red" : "cyan";
ctx.arc(finalX,finalY,size,0,Math.PI*2);
ctx.fill();

}

}

function createSphere(){

mode="sphere";

for(let i=0;i<particles.length;i++){

const u=Math.random();
const v=Math.random();

const theta=2*Math.PI*u;
const phi=Math.acos(2*v-1);

particles[i].baseX=sphereRadius*Math.sin(phi)*Math.cos(theta);
particles[i].baseY=sphereRadius*Math.sin(phi)*Math.sin(theta);
particles[i].baseZ=sphereRadius*Math.cos(phi);

}

}

function createText(text){

mode="text";

if(text.toLowerCase()==="rumeysa"){

let points=[];
let r=160;

for(let t=0;t<Math.PI*2;t+=0.02){

let x=16*Math.pow(Math.sin(t),3);
let y=-(13*Math.cos(t)-5*Math.cos(2*t)-2*Math.cos(3*t)-Math.cos(4*t));

points.push({
x:canvas.width/2 + x*r/16,
y:canvas.height/2 + y*r/16
});

}

for(let i=0;i<particles.length;i++){

let p=points[i%points.length];

particles[i].baseX=p.x-canvas.width/2;
particles[i].baseY=p.y-canvas.height/2;
particles[i].baseZ=(Math.random()-0.5)*40;

}

return;
}

ctx.clearRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="white";
ctx.font="bold 160px Arial";
ctx.textAlign="center";
ctx.textBaseline="middle";

ctx.fillText(text,canvas.width/2,canvas.height/2);

const data=ctx.getImageData(0,0,canvas.width,canvas.height);

let points=[];

for(let y=0;y<data.height;y+=6){
for(let x=0;x<data.width;x+=6){

const index=(y*data.width+x)*4+3;

if(data.data[index]>128){
points.push({x,y});
}

}
}

for(let i=0;i<particles.length;i++){

let p=points[i%points.length];

particles[i].baseX=p.x-canvas.width/2;
particles[i].baseY=p.y-canvas.height/2;
particles[i].baseZ=0;

}

}

input.addEventListener("input",(e)=>{

let text=e.target.value.trim();

if(text===""){
createSphere();
}else{
createText(text);
}

});

function init(){

particles=[];

const particleCount = 3500;

for(let i=0;i<particleCount;i++){
particles.push(new Particle());
}

createSphere();

}

let angle=0;

function animate(){

ctx.clearRect(0,0,canvas.width,canvas.height);

if(mode==="sphere"){
angle+=rotationSpeed;
}

particles.sort((a,b)=>b.z-a.z);

for(let i=0;i<particles.length;i++){

particles[i].updateRotation(angle);
particles[i].draw();

}

requestAnimationFrame(animate);

}

window.addEventListener("resize",()=>{

canvas.width=window.innerWidth;
canvas.height=window.innerHeight;

init();

if(input.value.trim()!==""){
createText(input.value.trim());
}

});

canvas.addEventListener("click",(e)=>{
for(let i=0;i<particles.length;i++){
particles[i].explode(e.clientX,e.clientY);
}
});

canvas.addEventListener("touchstart",(e)=>{
const touch = e.touches[0];
for(let i=0;i<particles.length;i++){
particles[i].explode(touch.clientX,touch.clientY);
}
},{passive:true});

init();
animate();

</script>
</body>
</html>
