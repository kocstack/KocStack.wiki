# Gridy a tabulkové výstupy

[Čeština](CS-Gridy) · [English](EN-Grids-and-tabular-output) · [Home](Home)

Grid je společná definice tabulkového výstupu, ne pouze HTML komponenta. Ovlivňuje seznam, filtry, řazení, schéma API a podklady exportu. Sdílenou definici upravujte na jednom místě.

- [Sloupce, filtry a řazení](CS-Gridy-Sloupce-a-filtry).
- [Výpočty, stránkování a exporty](CS-Gridy-Vypocty-a-exporty).

Pro MPA vykreslí `KocTableTagHelper.RenderGridForm(SimpleModel)` tabulku, filtr a související prvky. Backend data získává podle `GetGridDefinition()` a requestu. API nad tímto mechanismem vrací data a schema pro jiný frontend.
