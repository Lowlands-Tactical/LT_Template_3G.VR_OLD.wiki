Deze pagina zal stap voor stap uitleggen hoe je een missie met behulp van de LT_Template_3G.VR kunt maken. 

### Stap 1: 
Download de [Template](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/archive/master.zip).
### Stap 2: 
Pak het .zip bestand uit en sla de inhoud (het mapje LT_Template.VR) op in de ArmA 3 map in jouw 'Mijn documenten' onder jouw Arma profielnaam in de map MPMissions. De locatie is hoogstwaarschijnlijk als volgt, waarbij [gebruikersnaam] jouw Windows(!) gebruikersnaam is en [spelernaam] jouw ArmA profielnaam is.

`C:\Users\[gebruikersnaam]\Mijn Documenten\Arma 3 – Other Profiles\[spelernaam]\MPMissions\`

Omdat het mapje al bestaand wordt er door Windows automatisch “ - kopie” achter gezet.

### Stap 3: 
Geef het zojuist gekopieerde mapje een naam, bij voorkeur de naam van je scenario. Laat alles vanaf de **`.`** staan. Gebruik geen spaties in de naam van het mapje, maar gebruik underscore (oftewel het **`_`** teken) in plaats daarvan. Bijvoorbeeld: 

`Mijn_missie.VR - kopie`

### Stap 4: 
Verander vervolgens nu alles achter de **`.`** naar het gewenste terrein. Bijvoorbeeld: 

`Mijn_missie.Chernarus - kopie`


> Het is slim om een text-editor te gebruiken met syntax-highlighting. Voorbeelden zijn: [Sublime Text 2](https://www.sublimetext.com/), [Notepad++](https://notepad-plus-plus.org/) en [Atom](https://atom.io/).


### Stap 5: 
Open nu het mapje dat je net hebt vernoemt zodat je alvast wat dingen kunt aanpassen, alvorens we in ArmA 3 zelf aan de slag gaan. 
### Stap 6: 
Open het bestandje `mission.sqm` en scroll naar beneden naar regel 286 totdat je bij de tekst `class intel` uitkomt. Zoals je ziet staan in regel 288 en 289 de volgende stukjes tekst: 

`briefingName="*** MISSIE NAAM HIER ***";`
`overviewText="*** JOUW SAMENVATTING HIER ***";`

**Briefing name:**

Verander de tekst na het **`=`** teken tussen de quotes (“”) bij `briefingName` naar de naam van je missie. **Start altijd met “[LT-OP]” en zet daarna de naam van je missie neer en eindig met het versienummer**. Bijvoorbeeld: 

`briefingName=”[LT-OP] Mijn missie (v1)”;`

Voor meer informatie over versienummering zie [hier](http://forums.lowtac.nl/showthread.php?tid=27)

Kun je regel 286 niet vinden? Zie [hier](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/blob/master/mission.sqm#L286-L304).

**Overviewtext:**

Bij de `OverviewText` vul je na het **`=`** teken tussen de quotes (“”) nogmaals de naam van je missie, maar ditmaal zonder het "[LT-OP]"-stukje. Bijvoorbeeld:

`overviewText="Mijn missie (v1)";`

### Stap 7: 
Scroll nu naar regel 140. Daar staan ook drie elementen die je mag voorzien van informatie over jouw missie:

`author="*** JOUW NAAM HIER ***";
overviewText="*** HIER JOUW MOOIE TEKST ***";
onLoadMission="*** HIER JOUW MOOIE TEKST ***";`

Vul bij `author` jouw naam in tussen de quotes. 

Vul dan de `overviewText` in die je in. Deze tekst wordt getoond wanneer je in het missieselectie scherm klikt op de missie. Hier wordt meestal een korte samenvatting van de missie omschreven. Voor verdere uitleg zie de BIS [wiki](https://community.bistudio.com/wiki/Description.ext#overviewText)

Als laatste vul je jouw gewenste tekst in bij `onLoadMission`. Deze tekst zal dan verschijnen wanneer de missie wordt ingeladen. Voor verdere uitleg zie de BIS [wiki](https://community.bistudio.com/wiki/Description.ext#onLoadMission)

Indien je dit niet kunt vinden zie [hier](https://github.com/Lowlands-Tactical/LT_Template_3G.VR/blob/master/mission.sqm#L138-L157).

### Stap 8:
Geef jezelf een schouderklopje, je kunt ArmA 3 gaan opstarten...
### Stap 9:
### Stap 10:
### Stap 11: