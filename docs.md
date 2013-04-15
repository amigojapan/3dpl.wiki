<pre>
Rudimentary documentation for 3dpl
3dpl the 3D programming langauge Copyright 2012 Usmar A. Padow (amigojapan) usmpadow@gmail.com

This documentation describes the use of commands specific to 3dpl, 
for more documentation, see http://docs.unity3d.com/Documentation/ScriptReference/ 
Most Unity3D "JavaScript" commands should work in 3dpl, C# commands will not work in 3dpl.
Also, most regular JavaScript commands also work in 3dpl, like for loops and while loops
if statements function declarations and so on. There are some exceptions.

qb(name : String,x,y,z); //create cube
qb("mycube",0,0,0);

cl(name : String,color_); //set a cube color
cl("mycube",Color.green);

tx(name : String, textureFilenameOrUrl : String, source : String, WrapOnSides:int)//since Beta 1.3 puts a texture on a cube, argumens are cube-name, Texture file name or URL, "File" or "Web" (to decide where to get the texture from), number of sides to wrap the texturearound 1 or 6.
//Example, in Declarations:
qb("brick",0,0,0);
tx("brick", "picasso.png", "File",1);
alpha("brick",0.2);
//in Update function
rt("brick",100,100,100);
//Example 2, in Declarations:
qb("brick",0,0,0);
tx("brick", "http://upload.wikimedia.org/wikipedia/commons/2/2b/Clouds.JPG", "Web",1);
alpha("brick",0.5);
//in Update function:
rt("brick",100,100,100);

XMLObj(FileName:String,InstanceName:String, x:float, y:float, z:float)//Since Beta 2.0, Draws an object made in the Object editor
//Example: Note, first you have to make an object called cross.xml in the object editor and save it before this example will work
XMLObj("cross.xml","cross1",3,0,0);//creates the first instance of cross.xml at the coordinates provided the instace name is cross1
XMLObj("cross.xml","cross2",-3,0,0);//creates the second instance of cross.xml at the coordinates provided the instace name is cross2

sp(name : String, x:float, y:float, z:float)//Since Beta 2,0 Sets teh position of an cube or object to x y z ccoridinates
sp("mycube",3,3,3); will move the cube to coordinates x 3 y 3 z 3
sp("myXmlObjetInstance",3,3,3); will move myXmlObjetInstance to coordinates x 3 y 3 z 3

Variables, regular variables can be used, but if you want to pass a variable from
Declarations to Update function, you will need to use the vars "hash"
vars["myvariablename"]=value;//sets a variable
vars["x"]=5;//sets variable x to 5
vars["a"]="my name is Usmar";//sets the a variable to "my name is Usmar"
variables written in this way can be accessed in the update function as well
Note: Named variables only available in the new binaries since 2013/02/15 17:50 Japan Time

alpha(name : String, alpha_channel : float) {//sets alpha channel of a cube, Note: call after you set the color to a cube
//Example:Makes a half transparent cube
//make a red and blue blocks to see the contrast
for(x=-5;x<0;x++) {
  for(y=0;y<4;y++) {     
    qb("blueblock",x,y,1);
  }
}cl("blueblock", Color.blue);
for(x=0;x<5;x++) {
  for(y=0;y<4;y++) {     
    qb("redblock",x,y,1);
  }
}cl("redblock", Color.red);

qb("test",-0.5,1,0);
cl("test", Color.green);
alpha("test", 0.5);

Map(FileName:String,InstanceName:String,x:float, y:float, z:float)
//Renders a map made in teh Map Editor, use "Original Names" as the InstanceName if you want to keep the
 original names set in the map editor
You can find an example of how this function is used in the Car Simulator 5 program and other programs.

mv(name : String, x : float, y : float, z : float) //moves a cube (or Object) by a certain ammount  
mv("mycube",10,0,0);//this will move the cube by 10 to the right each frame
mv("camera",10,0,0);//this will move the camera by 10 to the right erotateach frame
mv("myXmlObjectInstance",10,0,0);//this will move myXmlObjectInstance by 10 to the right each frame

rt(name : String, x : float, y : float, z : float)//rotates a cube (or Object) by a certain ammount
rt("mycube",10,0,0);//this will rotate the cube by 10 to the right each frame
rt("camera",10,0,0);//this will rotate the camera by 10 to the right each frame
rt("myXmlObjectInstance",10,0,0);//this will  myXmlObjectInstance by 10 to the right each frame

cp(name : String, x : float, y : float, z : float)//sets the position of a cube
cp("mycube",5,5,5);//this will set the position of a cube to x=5 y=5 z=5

cd(nameA : String, nameB : String)//Collision Detecter, returns true if first cube collides with recond cube, otherwise returns false
if(cd("mycube1","mycube2")){//do something}//it will do something if mycube1 is colliding with mycube2

dl(name : String)//Deletes cube (or Object)
dl("mycube");//deletes mycube
dl("myXmlObjectInstance");//deletes myXmlObjectInstance
 
eq(nameA : String,nameB : String)//set to equal position of a and rotation of a cube to that of the camera
eq("mycube","camera");//this will set the position and rotation of the mycube to the position of the camera(it will no loger be visible because it is behind the camera)

ex(name : String)//returns if cube exists or not
if(ex("mycube")){//do something}//will do something if  the cube called mycube exists

cs()//clear screen
cs();//erases all cubes

sc(name : String, x : float, y : float, z : float) {//Scale a cube (or object), changes the dimentions of a cube, it will multiply the size of a bube(1 by default) by the x y and z parameters.... you can make cubes of different sizes and shapes with this...  well, some of them will not be cubes, but 3d rectangles
Examples:
//How to make small cubes
qb("halfcube",0,0,0);
sc("halfcube",-0.5,-0.5,-0.5);
//this could be used to say make small pellets eaten by a larger pac-man

//this will mae a cube that is half size
qb("rectangle",5,0,0);
sc("rectangle",3,1,0);
//this could be useful to make a floor, insted of using many cubes, you can use 1 huge rectangle...  this will be much faster

an(name : String, x : float, y : float, z : float)//Change euler angle, argument must be from 0 to 360 degrees
//document later

Audio(Music and sound) available since 3dpl ge Beta 3.1
AttachSound(CubeName : String, FileName : String) //attaches sound to an object cube or the camera
PlaySound(cubeName : String)//Plays sound attached to an object cube or camera
PlaySoundLoop(cubeName : String)//Plays sound attached to an object cube or camera in loop mode
StopSound(cubeName : String)//Stops a sound that is playing that is attached to to an object cube or camera
SetPitch(cubeName : String, Pitch:float)//Sets the pitch of a sound that is attached to to an object cube
 or camera
SetVolume(cubeName : String, Volume:float)//Sets the volume of a sound that is attached to to an object cube or camera
See the following programs for examples of how to use these functions:
audio test 3
audio test 4
Car Simulator 5
Helicopet Flight Simulator 3

Advanced stuff:
Colliders(available since 3dpl ge Beta 3.0). Colliders are cubes made in the Object Editor which where
 given a specific name before being placed on an object. Collider names that start with the name collider
 will be invisible during the game.
if you want visible colliders, give it any other name.

cdcm(Obj:GameObject, ColliderName : String):boolean Collision Detecter Collider with Map (available since 3dpl ge Beta 3.0)
//This function prevents objects from going thru walls and the floor on maps
//this example can be found in the Update function of the Car Simulator 4 program
if (Input.GetKey (KeyCode.UpArrow)&&!cdcm(vars["car"],"collider_front")) {//this will only move the car if the front collider is not touching the map
    mv("car0",0,0,10);
    rotate_tires();
}

cdcgo(Obj:GameObject):boolean Collision Detecter camera game object (available since 3dpl ge Beta 3.0)
//this example can be found in the Update function of the DUNGEON 3 program
if(cdcgo(vars["spider1"]))//if the spider still exists and the camera colides with the spider then:
  sp("camera",0,1,-10);//set player to beginning of level(he died)

New collision detection funcions in 3dpl ge beta 3.1
cdoocwc(Obj:GameObject, ColliderName : String):boolean 	//Collision Detecter Other objects's colider with camera

//this is a snippet of DUNGEON 5 where these functions are used
eq("Camera_Coliders0","camera");//make the camera colliders follow the camera
if(cdoocwc(vars["trap1"],"collider_trap"))
  sp("camera",0,1,-10);//set player to beginning of level(he died)
if(cdcgo(vars["spider1"]))//if the spider still exists and the camera colides with the spider then:
  sp("camera",0,1,-10);//set player to beginning of level(he died)
if(cdcgo(vars["key"])) {//if the key still exists and the camera colides with the key then:
  dl("keys");
  mv("door2",0,100,0);
}

cdco(Obj1:GameObject, ColliderName : String,Obj2:GameObject):boolean //Collision Detecter Collider with
 Object
I have not used this function yet, but theoretically you should be able to use it to detect collision between two objects, for example if two missiles colide or two cars crash.

//Example of how to use classes in 3dpl
//Declarations:
class myclass {
    var color;
}
myinstance = new myclass();
myinstance.color=Color.green;
qb("a",0,0,0);
cl("a",myinstance.color);

//Example that gets an object instance from declarations into update
//Declarations:
class Test{ 
        var xspeed=5;
}
vars["myobj"]= new Test();
qb("a",0,0,0);
//Update Function:
mv("a",vars["myobj"].xspeed,0,0);

//How to make other shapes other than cubes
//you can use any of the primitive types: Sphere Capsule Cylinder Cube Plane
//Declarations:
stuff, I will let you figure it out by reading the unity documentation. This and other such functionality is particularly useful for Linux users that want to make Unity3d programs in Linux. And remember: "With lots of power comes lots of responsibility"
var sphere=GameObject.CreatePrimitive(PrimitiveType.Sphere);
sphere.name="MyNewSphere1";
sphere.renderer.material = CubeMaterial;
cubes.push(sphere);
//Update function
mv("MyNewSphere1",1,1,1);
<pre>