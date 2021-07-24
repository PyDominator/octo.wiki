Bienvenidos a la Guia de Instalacion de BSPWM by PyDominator!

iniciemos con una oracion: "padre nuestro que estas en los cielos..." a que, pense que era la pagina de la Iglesia xD 

ahora si, iniciemos.

PRIMER PASO

lo primero que debemos hacer es entrar a los siguientes repositorios:

a) https://github.com/baskerville/bspwm
b) https://github.com/baskerville/sxhkd

El primero corresponde al BSPWM como su nombre lo indica y el segundo corresponde a la herramienta mediante la cual gestionaremos los shortcuts

ahora una vez veamos el contenido de ambos repositorios vamos a clonarlos a la carpeta ~ o /home/<usuario>.

SEGUNDO PASO

Una vez que hayamos clonado los repositorios y tengamos acceso via local van a cagarla moviendo todo a /dev/null okno, en realidad vamos a mover los archivos a la carpeta oculta .config una vez tengamos eso en esa carpeta vamos a hacer el maravilloso comando 

sudo apt install bspwm -y

y vamos a cargarnos la sesion actual: kill -9 -1

TERCER PASO

Ahora si empieza lo chido, si hiciste todo bien y no moviste los archivos al /dev/null deberas estar en un escritorio totalmente negro que al undir la tecla windows + enter se te abrira una consola, si todo correcto. 

ahora te metes a la carpeta .config y luego a la carpeta bspwm.

una vez ahi instalaremoss feh

sudo apt install feh -y

ahora editaremos el bspwmrc y... lo borramos todo wajajajja y meteremos el contenido del bspwmrc de este repositorio, y solo basta con poner una imagen en la carpeta ~/Desktop/<user>/Images/Wallpaper.jpg

solo debes modificar en el bspwmrc de este repo el nombre de usuario y crear una carpeta con el mismo nombre, si se que es muy basico pero los seguidores de tu linuxtuber favorito necesitan estas especificaciones :dagger: 

perfecto.. en este punto tienes un entorno con un fondo personalizado pero nada mas.

PASO CUATRO

ahora instalaremos la polybar.. de nuevo mediante repo 

https://github.com/polybar/polybar

ahora moveremos el repo a .config y abrimos la carpeta ~/.config/polybar ahora y abrimos primero el launch.sh y... borramos todo y metemos el contenido de mi archivo launch.sh, para asegurar recomiendo darle chmod +777 launch.sh, a continuacion abriremos el current.ini y borramos todo y metemos el contenido de mi archivo.

ahora en este punto tendremos una barra como esta

https://imgur.com/a/4AbE9xW

con ip incluida, asi de amable soy. 

PASO QUINTO

ahora vienen las instalaciones fuertes.

sudo apt install picom -y
sudo apt install polybar -y
sudo apt install ranger -y
sudo apt install firejail -y
sudo apt install firefox -y
sudo apt install rofi -y 

en este punto tendras un entorno guapo, pero el rofi es como tu linuxtuber favorito, osea no da la talla asi que haremos lo siguiente 
https://www.youtube.com/watch?v=HJExJ3PjUCg

ahora reiniciamos el equipo y shimpum tenemos todo configurado...  magia no usaron unas pocas neuronas cosa que tu linuxtuber no puede hacer 

seguiremos configurando la vaina 

PASO SEXTO

instalamos los hack nerd fonts desde su pagina https://www.nerdfonts.com/ y ahora ya salen los simbolitos :+1: pero no hemos terminado, para nada 

instalamos tmux 

sudo apt install tmux -y

y el tema oh my tmux https://github.com/gpakosz/.tmux

ahora que tenemos eso, aprendemos a manejar tmux, eso no lo explico yo con suerte zatiel hara videito

ahora que tenemos tmux vamos a hacer los siguiente 

sudo apt install zsh -y

y esperamos un poco ahora que se instala zsh vamos a reiniciar de nuevo y luego decir zsh y se nos abrira una terminal, de nuevo, como tu linuxtuber favorito osea sosa y fea

ahora instalaremos la preciosa powerlevel10k desde su github https://github.com/romkatv/powerlevel10k y leeremos su guia de instalacion 

ya tenemos una zsh bonita ahora la asignamos como shell principal, cosa que deberian saber y si no preguntenle a tito zatiel 

y nos dirigimos a ~ y abrimos el archivo .zshrc con tu enano de confianza y lo borramos y metemos el mio 

LISTO SI HICISTE TODO BIEN TIENES MI CONFIGURACION DISFRUTALA

pd: tu linuxtuber favorito no me odies y zatiel te quiero 