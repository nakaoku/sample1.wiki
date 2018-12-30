get,install JDK from oracle.com

https://libgdx.badlogicgames.com/nightlies/dist/gdx-setup.jar
download jar

exec jar
Destination  D:\andro_libgdx as new create.
android sdk  C:\Users\n\AppData\Local\Android\Sdk

done. !! 
--
create new pj myapp at studio. 
put jar at libs-dir.

<myapp>\app\libs\
   gdx.jar
   gdx-box2d.jar

edit <pj>\app\build.gradle
add 2entry in dependencies{}

    implementation files('libs/gdx-box2d.jar')
    implementation files('libs/gdx.jar')


