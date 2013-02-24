[loops explained in scratch for novice programmers video](http://youtu.be/YFaoRyxrUhM)
[for loops while loops do while loops explained for novice programmers in 3dpl video](http://youtu.be/X11euX27NqY)
`
everything goes in Declarations:

everything goes in Declarations:

//In 3dpl there is no built in repeat statement, 
//instead we have for loops(it is possible to create a repeat statement, but that is out of the scope of this tutorial)
//for loops
for(var a=0;a<4+1;a++) {//a++ means a=a+1
  qb("BlueCubes",a,0,0);//create cube
}
cl("BlueCubes", Color.blue);

for(var b=2;b<5;b++) {
  qb("GreenCubes",b,b,0);//create cube
}
cl("GreenCubes", Color.green);

//nested loops
for(x=0;x<5;x++) {
  for(y=0;y<4;y++) {     
    qb("block",x,y,0);
  }
}

//forever loops in scratch is while(ture){} in 3dpl
vars["a"]=0;
while(true) {
  vars["a"]=vars["a"]+1;
  if(vars["a"]==4) {
    break;
  }else{
    qb("Cubes",vars["a"],0,0);
  }

}

//Do until loops (checks the condition at the end of the loop)
vars["a"]=0;
do {
  vars["a"]=vars["a"]+1;
  qb("Cubes",vars["a"],0,0);
} while (vars["a"]!=4);
`