# ⚠️ WARNING! ⚠️ 

Very first version of the document, not yet reviewed. It could contain mistakes or inaccuracies. 

[original on Notion](https://www.notion.so/RLAB-creare-e-eseguire-modelli-URDF-con-troubleshooting-minimo-a55343567d0f46c2a139ce1488206a94)

# RLAB — creare e eseguire modelli URDF — con troubleshooting minimo

Link Aulaweb:

[https://2021.aulaweb.unige.it/course/view.php?id=5259](https://2021.aulaweb.unige.it/course/view.php?id=5259)

vedi documentazione di Gazebo:

[https://classic.gazebosim.org/](https://classic.gazebosim.org/)

Molto utile per URDF, ma non solo:

[https://articulatedrobotics.xyz/](https://articulatedrobotics.xyz/)

Link utili sulla specifica di URDF/XACRO:

indice generale → [http://wiki.ros.org/urdf/XML](http://wiki.ros.org/urdf/XML)

riguardo i links → [https://wiki.ros.org/urdf/XML/link](https://wiki.ros.org/urdf/XML/link)

riguardo i joint → [http://wiki.ros.org/urdf/XML/joint](http://wiki.ros.org/urdf/XML/joint)

nello specifico di XACRO → [https://wiki.ros.org/xacro](https://wiki.ros.org/xacro)

---

Diversi esempi di URDF qui:

[https://github.com/CarmineD8/robot_urdf](https://github.com/CarmineD8/robot_urdf)

Una repo interessante per capire lo standard URDF/XACRO:

[https://github.com/joshnewans/urdf_example](https://github.com/joshnewans/urdf_example)

Miei esperimenti:

[https://github.com/programmatoroSeduto/arm_urdf](https://github.com/programmatoroSeduto/arm_urdf)

---

# Di base su URDF

- formato XML
- permette di descrivere un robot che abbia una *struttura ad albero* in cui diversi link sono collegati l’uno all’altro dai joints

## Limitazioni di URDF

- non è possibile descrivere più robot nello stesso file
- massimo 3 strutture per un parallel robot
- i ink sono corpi rigidi; impossibile simulare robot con link elastici

## Tag robot — incipit di un URDF file

Incipit classico del file URDF:

```xml
<?xml version="1.0" ?>
<robot name="robot_my">
	<!-- ... robot description ... -->
</robot>
```

il tag robot contiene la descrizione dell’intera struttura. Questo incipit è comune a tutti i file che compongono il modello, in caso tu voglia usare XACRO o Gazebo. 

# Definire i link

~~vedi reference ufficiale → [urdf/XML/link - ROS Wiki](http://wiki.ros.org/urdf/XML/link)~~

per saperne di più → [https://wiki.ros.org/urdf/XML/link](https://wiki.ros.org/urdf/XML/link)

Un link è un componente del robot. Ha una sua massa, una sua inerzia (con un suo centro di massa, URDF permette di specificare la matrice di inerzia del componente rispetto ad un certo punto interno), una sua visualizzazione e una sua area di collisione. E’ il joint a dire come esso è collegato con altri link. 

![link_URDF](https://user-images.githubusercontent.com/49157912/175070102-cd2223a9-0e0d-46ca-9328-b3c55caf1e5f.png)

Il prmo link ce viene definito viene anche contrassegnato come *root link*. Lo standard specifica che il root link non può avere un’inerzia. 

Un link si definisce col tag link come segue:

```xml
<link name="link_name">
	<!-- ... -->
</link>
```

## Struttura generale del tag Link

```xml
<link name="my_link">

<visual>
<geometry> ... </geometry>
<origin>
<material>
</visual>

<collision>
<geometry> ... </geometry>
<origin>
</collision>

<inertial>
<mass>
<origin>
<inertia>
</inertial>

</link
```

## Fisica dei link

Diamo qui i tag per definire la fisica di un componente.

### Tag inertial

```xml
<inertial>
  <mass value="5"/>
	
  <origin 
		rpy="0 0 0" 
		xyz="0 0 0.1"/>
	
  <inertia 
		ixx="0" iyy="0" izz="0"
		ixy="0" ixz="0" iyz="0" />
</inertial>
```

il tag `mass` esprime la massa in Kg, ovvio.

Il tag `origin` dichiara il punto, rispetto al frame del componente, rispetto al quale viene data la matrice di inerzia col tag `inertia`. Una matrice diagonale significa che il punto dato è il centro di massa. 

tipicamente usando XACRO viene definita una inerzia di default, in modo da non doverla specificare ogni volta. 

### Tag *collision*

il tag collision serve a definire la forma dell’area di collisione del componente. Funziona come il tag `visual`. 

```xml
<collision name="collision_box_name">
  <geometry>
    ... forma della collisione ...
  </geometry>
</collision>
```

tipi di collision volume:

- box — size=”0 0 0”
- spere — radius=”0”
- cylinder — length=”0” radius=”0”

NOTA BENE: lo stesso link può avere più aree di collisione, perciò dare un nome ad ogni collision volume è utile per distinguere dove è avvenuta la collisione. 

## Tag *material*

Nota bene: questo tag influisce solo sulla rappresentazione RViz del robot. Definizione di un material: a livello globale, 

```xml
<material name="black">
	<color rgba="0.0 0.0 0.0 1.0"/>
</material>
```

- colori già pronti
    
    In caso il colore che ti serve non si trova qui, puoi sempre usare un color picker ed estrarre la tua combinazione giustain RGBA
    
    ```xml
    <material name="black">
      <color rgba="0.0 0.0 0.0 1.0"/>
    </material>
    
    <material name="blue">
      <color rgba="0.203125 0.23828125 0.28515625 1.0"/>
    </material>
    
    <material name="green">
      <color rgba="0.0 0.8 0.0 1.0"/>
    </material>
    
    <material name="grey">
      <color rgba="0.2 0.2 0.2 1.0"/>
    </material>
    
    <material name="orange">
      <color rgba="1.0 0.423529411765 0.0392156862745 1.0"/>
    </material>
    
    <material name="brown">
      <color rgba="0.870588235294 0.811764705882 0.764705882353 1.0"/>
    </material>
    
    <material name="red">
      <color rgba="0.80078125 0.12890625 0.1328125 1.0"/>
    </material>
    
    <material name="white">
      <color rgba="1.0 1.0 1.0 1.0"/>
    </material>
    ```
    

Utilizzare un material in un link:

```xml
<link name="..." >
	...
	<material name="il_tuo_colore_preferito"/>
	... 
</link>
```

## Aspetto visivo del link — tag visual

Il tag `visual` specifica come il link viene mostrato e la forma del link. Ammesse istanze multiple del tag per lo stesso link. 

```xml
<visual>
	<!-- opzionale -->
	<origin rpy="0 0 0" xyz="0 0 0" />

	<!-- Obblgatorio specificare una forma del link -->
	<geometry>
		<!-- ... -->
	</geometry>
	
	
</visual>
```

Ogni visual rappresenta un pezzo del robot, senza però essere un componente effettivo del robot. Le visuals permettono perciò di costruire una rappresentazione grafica del componente senza però creare nuovi link; ecco perchè uno stesso link può avere più visuals diverse. 

### Tipi di geometrie

Box: size lungo i 3 assi

```xml
<geometry>
	<box size="0.5 0.3 0.07" />
</geometry>
```

Sphere: prende solo il raggio

```xml
<geometry>
	<sphere radius="0.05" />
</geometry>
```

Cylinder: prende l’altezza (length) e il raggio

```xml
<geometry>
	<cylinder length="0.04" radius="0.1" />
</geometry>
```

# Definire i joint

per saperne di più → [http://wiki.ros.org/urdf/XML/joint](http://wiki.ros.org/urdf/XML/joint)

Un joint collega due link, e specifica come il link “child” si può muovere rispetto al link “parent”, vedi figura. 

![joint_URDF](https://user-images.githubusercontent.com/49157912/175070093-285be5be-72ee-4acd-ac79-921ffb7b5ccc.png)

Ecco la struttura generale del tag Joint:

```xml
<joint name="joint_name" type="joint_type">
	<parent link="link_name" />
	<child link="link_name" />
	<origin xyz="0 0 0" rpy="0 0 0" />
	<axis xyz="1 0 0" />
	<limit lower="0" upper="0" velocity="0" effort="0"/>
	<joint_properties damping="1.0" friction="1.0"/>
</joint>
```

Note su alcuni campi dubbi:

- origin: la “trasformazione” dal parent al child, specificata in una sestupla [x,y,z,roll,pitch,yaw]. *Immagina che il joint venga applicato all’origine del child*.
    
    *le coordinate vengono date rispetto al frame del parent*
    
- axis è l’asse di azione del joint *rispetto al joint frame*, e specifica la direzione rispetto al quale avviene il moto, qualunque esso sia (dipende dal tipo di joint).
- l’applicabilità del tag limit dipende dal tipo di joint, così come anche le unità di misura

## Tipi di joint

- prismatic
- revolute (per rotazioni limitate)
- continuous (per rotazioni illimitate)
- fixed (implementano il moto rigido di un componente rispetto ad un altro)
- planar (il componente è libero di muoversi lungo il piano perpendicolare all’asse del joint)
- floating (il componente mantiene tutti i suoi 6 gradi di libertà ma è soggetto al moto rigido con il parent)

# Xacro URDF

per saperne di più → [https://wiki.ros.org/xacro](https://wiki.ros.org/xacro)

sta per XML Macro. Questa specifica aggiunge un livello di astrazione in più al semplice URDF, in modo da rendere il codice più flessibile e ad eliminare cose come le ripetizioni nel codice. 

<aside>
💡 *DRY (Don’t Repeat Yourself)*

</aside>

## Incipit file Xacro

tutti i file devono avere questo incipit e lo stesso identico nome, anche quando sono file da includere. 

```xml
<?xml version="1.0" ?>
<robot name="name" xmlns:xacro="http://www.ros.org/wiki/xacro">
	...
</robot>
```

## Operazioni matematiche

per inserire il pi greco nelle formule, `field="${pi}"` e per fare i conti basta mettere le operazioni tra parentesi graffe, tipo `field="${pi/2}"` oppure anche cose del tipo

`${4*arm_radius + pi}`

Vedi questo esempio di macro per capire quanto può essere flessibile questo sistema:

```xml
<xacro:macro name="inertial_box" params="mass x y z *origin">
    <inertial>
        <xacro:insert_block name="origin"/>
        <mass value="${mass}" />
        <inertia ixx="${(1/12) * mass * (y*y+z*z)}" ixy="0.0" ixz="0.0"
                iyy="${(1/12) * mass * (x*x+z*z)}" iyz="0.0"
                izz="${(1/12) * mass * (x*x+y*y)}" />
    </inertial>
</xacro:macro>
```

### Definire costanti

Le operazioni matematiche possono anche includere delle costanti definite a livello globale. Specifica le costanti con questa sintassi:

```xml
<xacro:property name="prop_name" value="prop_value" />
```

Per usare la costante nel codice, usa la sintassi `${expr}` dove l’espressione interna è un’operazione che richiama la costante definita. 

## Separazione dei file

Per includere un file esterno, usa

```xml
<xacro:include filename="first_file.xacro" />
```

Si sottintende che la root folder sia quella da cui viene richiamato il file XACRO attualmente in elaborazione, altrimenti puoi usare anche path assoluti. 

permessi anche include innestati, “a catena”.

## Macros

Definizione di una macro. Per usare una variabile usa la sintassi `${exp}` dove `exp` è un’operazione matematica contenente uno o più parametri della macro. 

Nota bene: i parametri che iniziano per `*` vengono trattati come stringhe e perciò non necessitano dell’operatore visto sopra per il rimpiazzamento: semplicemente il sistema li applica così come sono. 

Ovviamente sono permesse espansioni innestate. 

```xml
<xacro:macro name="macro_name" params="p1 p2 p3 ...*str1 *str2 ..." >
	...codice...
</xacro:macro>
```

Richiamare una macro: la macro viene semplicemente espansa con tutti i replacement del caso. 

```xml
<xacro:macro_name p1="" p2="" ... str1="" str2="" ... />
```

richiamare una macro *aggiungendo al suo interno un altro pezzo di XML.* Il pezzo di XML dichiarato verrà aggiunto proprio sotto il primissimo tag della macro, o comunque nello scope più esterno. 

```xml
<xacro:macro_name p1="" p2="" ... str1="" str2="" ... >
	...codice...
</xacro:macro_name>
```

- un esempio di macro XACRO
    
    dichiarazione:
    
    ```xml
    <xacro:macro name="inertial_box" params="mass x y z *origin">
        <inertial>
            <xacro:insert_block name="origin"/>
            <mass value="${mass}" />
            <inertia ixx="${(1/12) * mass * (y*y+z*z)}" ixy="0.0" ixz="0.0"
                    iyy="${(1/12) * mass * (x*x+z*z)}" iyz="0.0"
                    izz="${(1/12) * mass * (x*x+y*y)}" />
        </inertial>
    </xacro:macro>
    ```
    
    utilizzo:
    
    ```xml
    <xacro:inertial_box mass="12" x="2" y="3" z="4">
        <origin xyz="0 2 4" rpy="0 0 0"/>
    </xacro:inertial_box>
    ```
    

# Simulazione

## Lanciare Gazebo

### Caricare il modello

Affinchè Gazebo veda il modello basta solo dare il percorso del modello urdf/xacro come parametro `model` da launch file. 

```xml
<!-- sintassi generale --> 
<arg name="model" default="$(find my_package)/urdf/my_mode.urdf" />

<!-- il comando accetta anche file XACRO --> 
<arg name="model" default="$(find my_package)/urdf/my_mode.xacro" />
```

Ricorda poi di caricare la descrizione nel parameter server:

```xml
<param name="robot_description" command="$(find xacro)/xacro --inorder $(arg model)" />
```

### Lanciare il programa

Il metodo generale è usare il launch file già incluso nel package `gazebo_ros` che contiene tutto quello che serve per avviare Gazebo. 

```xml
<include file="$(find gazebo_ros)/launch/empty_world.launch"> 
	<arg name="paused" value="true"/>
</include>
```

### Spawn del modello

puoi modificare il nome del modello, vedi attributo `args`.

```xml
<node pkg="gazebo_ros" type="spawn_model" name="urdf_spawner"
	respawn="false" output="screen"
	args="-urdf -model robot1 -param robot_description -z 0.05"/>
```

NOTA BENE: assicurati che il modello si trovi effettivamente nella cartella data come argomento, altrimenti semplicemente non verrà visualizzato nulla nella simulazione. 

## Lanciare RViz

VEDI PRIMA COME LANCIARE GAZEBO!

Prima di tutto carica il modello nel parameter server. Rviz è formato da tre componenti: i primi due sono nodi di servizio, mentre il terzo è proprio l’interfaccia grafica. 

```xml
<node 
	name="joint_state_publisher_gui" pkg="joint_state_publisher_gui" 
	type="joint_state_publisher_gui" />

<node 
	name="robot_state_publisher" pkg="robot_state_publisher" 
	type="robot_state_publisher" /> 

<node 
	name="rviz" pkg="rviz" type="rviz" 
	args="-d $(find urdf_tutorial)/urdf.rviz" />
```

Per lanciare RViz puoi dare l’arg come mostrato sopra, oppure dare un config file diverso. 

Usa lo spawner con RViz e Gazebo già aperti per spawnare il modello di robot in entrambe le simulazioni. 

# ROS tools

## Syntax checking

molto utile per i file scritti a mano. C’è un’applicazione installata con ROS che controlla la sintassi dei file URDF:

```bash
# nota che prima va installato
apt-get install -y liburdfdom-tools

# funziona solo su file URDF puri (però accetta il formato .xacro)
# no nodi del tipo <xacro:... />
check_urdf <urdf_file.urdf>
```

## Generazione URDF da un modello di robot

c’è in giro un pacchetto obsoleto, vedi → [https://answers.ros.org/question/390598/rosrun-xacro-xacropy-homesalehdownloadspolarissimulationmodel-mainrbcar_udm_wssrcrbcar_commonrbcar_descriptio-rosrun-couldnt-find-executable-named/](https://answers.ros.org/question/390598/rosrun-xacro-xacropy-homesalehdownloadspolarissimulationmodel-mainrbcar_udm_wssrcrbcar_commonrbcar_descriptio-rosrun-couldnt-find-executable-named/)

il problema è semplice da risolvere: basta togliere `.py` dalla chiamata all’eseguibile. 

```bash
roscore &

# usa il package
rosrun xacro xacro <in_file.xacro> -o <out_name>
```

## Schema del robot

è possibile ricavar elo schema grafico del robot con l’applicazione

```bash
urdf_to_graphiz <urdf_file.urdf>
```

# Troubleshooting

## WARN — Inerzia al primo nodo non supportata

vedi soluzione in questo post → [https://answers.ros.org/question/192817/error-msg-the-root-link_base-has-an-inertia-specified-in-the-urdf-but-kdl/](https://answers.ros.org/question/192817/error-msg-the-root-link_base-has-an-inertia-specified-in-the-urdf-but-kdl/)

L’errore è di questo tipo:

```xml
[ WARN] [1653916723.536752700]: The root link base_link has an inertia specified in the URDF, but KDL does not support a root link with an inertia.  As a workaround, you can add an extra dummy link to your URDF.
```

per correggerlo, crea un “dummy” come primo nodo del parallel robot, vale a dire un link vuoto. Lo schema con cui dovrebbe iniziare un URDF file è questo:

```xml
<link name="dummy" >
</link>

<link name="first_real_link">
	...
</link>

<joint name="dummy_joint" type="fixed" >
	<parent link="dummy" />
	<child link="first_real_link" />
	<origin xyz="0 0 0" rpy="0 0 0" />
</joint>
```

## RViz — non visualizza niente

ricorda di avviare la simulazione su Gazebo prima di mettere a posto RViz! Se usi i comandi dati sopra, la simulazione verrà avviata in pausa, perciò non sarà inviata alcuna informazione a RViz fin quando la simulazione non verrà avviata. 

## RViz — **No transform from [x] to [base_link]**

Il problema è quello riportato in questo post → https://github.com/RBinsonB/nexus_4wd_mecanum_simulator/issues/1

Le ruote vengono visualizzate in centro e RViz non riesce ad interpretare le trasformazioni geometriche tra i componenti. 

la soluzione? *Non avvare RViz con argomenti!* La procedura corretta è quella nella repository. 

Nota che questo errore potrebbe capitare anche in altre occasioni. Guarda sempre il log sulla console per sicurezza.

## RViz — No transform e strano warning invadente

vedi issue qui → [https://answers.ros.org/question/377796/tf_repeated_data-ignoring-data-with-redundant-timestamp-for-frame-link_left_wheel-at-time-618268000-according-to-authority-unknown_publisher/](https://answers.ros.org/question/377796/tf_repeated_data-ignoring-data-with-redundant-timestamp-for-frame-link_left_wheel-at-time-618268000-according-to-authority-unknown_publisher/)

è una issue molto comune in RViz, che sottintende una cattiva configurazione dei plugin Gazebo. Il varning è di questo tipo:

```
Warning: TF_REPEATED_DATA ignoring data with redundant timestamp for frame link_left_wheel at time 618.268000 according to authority unknown_publisher
```

## RViz — strani glitch in ROS control

Nel mio caso i glitch erano causati dalla velocità troppo bassa settata per i joint del manipolatore. La velocità dovrebbe essere sempre abbastanza alta affinchè la simulazione non dia problemi (avrei parecchie obiezioni a quest’ultima affermazione, ma per ora bene così)

Un’altra raccomandazione scritta sulla documentazione ufficiale (onestamente non ricordo dove) è quella di disattivare l’accelerazione hardware, che non è supportata in genere dalle macchine virtuali:

vedi anche → [https://stackoverflow.com/questions/59790350/qstandardpaths-xdg-runtime-dir-not-set-defaulting-to-tmp-runtime-aadithyasb](https://stackoverflow.com/questions/59790350/qstandardpaths-xdg-runtime-dir-not-set-defaulting-to-tmp-runtime-aadithyasb)

```
export LIBGL_ALWAYS_SOFTWARE=1

# o anche
export XDG_RUNTIME_DIR=/some/directory/you/specify 
export RUNLEVEL=3
```

La causa di questo problema è questo plugin:

```
<gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>arm_robot</robotNamespace>
      <robotSimType>gazebo_ros_control/DefaultRobotHWSim</robotSimType>
      <legacyModeNS>true</legacyModeNS>
    </plugin>
  </gazebo>
```

Nota in ogni caso che lo state publisher GUI serve solo per osservare le funzionalità in RViz prima di simulare la fisica del robot; quindi per forza Gazebo e RViz non vanno d’accordo!

# Note geometriche

## Centro geometrico

Vei tag che specifica l’inerzia del componente. Di default l’origine di un link è piazzata nel centro di massa del link, a meno di non specificare un’origine diversa. 

## Origini del link e del joint

L’origine dentro al tag link indica dove viene piazzato il joint “precedente”. 

L’origine del joint specifica dov’è piazzato il joint “successivo”