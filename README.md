# Trupetzii-AI-Text-Helper
Site care te ajuta sa inveti pentru teste si examene mai usor.
# HOW-DOES-THE-APP-WORK
Site-ul trimite imaginile selectate de utilizator,iar serverul le proceseaza in text/audio si le salveaza.Pot fi uploadate mai multe imagini deodata,fie prin selectarea a mai multor poze sau prin folosirea functiei Drag&Drop.<br>
In "My Library" se afla toate fisiere generate de catre utilizator.Cele audio pot fi ascultate,iar cele text pot fi vizualizate daca apesi pe caseta respectiva lor.
<h2>Technical-Stuff</h2><br>
Aplicatia foloseste un agent de recunoastere a scrisului(de mana pe foaie neliniata),care il transforma in text.Aceasta mai foloseste si un agent de interpretare vocala a textului,care poate identifica limba in care a fost scris textul.<br>
Pentru comunicarea dintre site(utilizator) si server sunt folosite metode POST si GET.<br>
Parola este introdusa in baza de date printr-un algoritm de criptare.Astfel,aceasta nu poate fi extrasa din baza de date,ci doar un sir pseudo-random de caractere.<br>

# HOW-TO-RUN
1. Instaleaza toate librariile din fisierul "requirements.txt"(versiunea trebuie sa fie aceeasi cu cea din fisier).
2. Instaleaza VSC(VS Code).Dupa aceea adauga extensia LiveServer.
3. In folderul principal,apasa click dreapta si selecteaza varianta "open with Code".
4. Odata ce s-a deschis proiectul in VSC,avand mouse-ul peste fisierul "index.html",apasa click dreapta si selecteaza varianta "Open With LiveServer".Astfel site-ul iti va aparea in browserul default.
5. Instaleaza python 3.13.
6. Deschide terminalul in folderul backend/server si scrie comanda "python server.py".Astfel se va porni serverul.
