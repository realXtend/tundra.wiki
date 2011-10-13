in scenes/TaigaExport/BeneathTheWaves.txml
which uses the data from http://www.realxtend.org/world/BeneathTheWaves/

screenshot (ancient with naali 0.0.2 :) http://dl.dropbox.com/u/1002746/coral_avfish_naali.jpg

exported with naali 0.3's 'backup opensim scene' feature to a txml, which is then converted with tools/taiga2tundra.py . it now creates EC_Materials (a tundra 2 feature) to show textures which didn't have ogre materials in opensim -- the old naali (0.x) supported those SL style direct texture assignments, but that was dropped in 1.0 .. as you need to have a material in ogre for anything to show anyway.

meta:
  is_a scene


