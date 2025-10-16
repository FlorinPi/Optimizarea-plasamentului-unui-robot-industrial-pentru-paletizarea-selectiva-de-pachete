# Optimizarea-plasamentului-unui-robot-industrial-pentru-paletizarea-selectiva-de-pachete
Acest proiect prezintă o simulare completă a unei celule robotizate ABB în mediul RobotStudio, dedicată procesului de paletizare automată și selectivă a pachetelor. Sistemul include o bandă transportoare, un robot industrial ABB, și zece containere corespunzătoare celor zece tipuri diferite de pachete. Acesta este controlat printr-o comunicare TCP/IP cu aplicația externă Hercules, care transmite către robot informații privind tipul și orientarea (X, Y, Z) pachetelor.

Robotul, programat în limbajul RAPID, preia pachetele de pe o bandă transportoare și le plasează automat în containere specifice fiecărui tip de pachet. Paletizarea se realizează tridimensional, în configurația 4×3×2.  

Sistemul simulează un flux industrial complet, incluzând:
- generarea și identificarea pachetelor
- manipularea și plasarea automată
- gestionarea containerelor pline (cu pauză de descărcare)

Proiectul demonstrează integrarea dintre controlul robotic ABB și comunicația externă în rețea, oferind un exemplu practic de automatizare industrială inteligentă.

**Tehnologii**: ABB RobotStudio · RAPID · TCP/IP Socket Communication · Hercules (client TCP)
