# About
Dit is een missie template voor de Nederlands ArmA 3 clan: Lowlands Tactical

Het bestaat uit twee delen:
* Deze missie template voor in EDEN
* Een mod met alle scripts en settings in https://github.com/Lowlands-Tactical/LT_Template_Base

# Ontwikkel omgeving opzetten
1) Check out [deze missie template](https://github.com/Lowlands-Tactical/LT_Template_3G.VR) in je mpmissions directory tijdens het clonen met de GitHub desktop client.

2) Installeer van Mikero's PBO tools `makepbo`

3) Maak in je ArmA 3 mapje de mapjes `@lt_template_base\Addons`

4) Maak een bestandje genaamd `x_build.bat` en geef het de volgende inhoud:
`del lt_template_base.pbo` 
en daaronder `makepbo -UPX none LT_Template_Base`

5) Check out [de mod gedeelte van de template](https://github.com/Lowlands-Tactical/LT_Template_Base) en plaats deze in de nieuwe addons map.

6) Bij elke wijziging aan deze bron bestanden dien je de bat uit te voeren en een .pbo te genereren

.7) Bij het testen laad dan de nieuwe mod in naast de LowTac modset zoals dit:
![](http://i.imgur.com/Ro4jRim.png)

8) Open in Eden in multi player de preset en test stuff.