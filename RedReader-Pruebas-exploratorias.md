Las pruebas en esta primera etapa son exploratorias con el fin de encontrar defectos entre los dos archivos apk suministrados de la aplicación(RedReader). Es por esto que no se hace uso de herramientas automatizadas sino que se realiza un proceso manual de instalación y exploración.

A continuación se listan las funcionalidades sobre las que se encontraron defectos de la aplicación comparando ambos apk con base en las pruebas exploratorias:

**1.** Recién se abre la aplicación, el pop up de Log in muestra un mensaje diferente:

**Apk Limpia:** Accounts
<br>
**Apk modificada:** MISO4208

<img src="https://github.com/NATHA1096/PruebasAutomaticas-Parcial1/blob/master/RedReader/Pruebas-exploratorias/apk-limpia/login.png" width="30%" />
<img src="https://github.com/NATHA1096/PruebasAutomaticas-Parcial1/blob/master/RedReader/Pruebas-exploratorias/apk-modificada/login.png" width="30%" />

2. En la pantalla principal (y en todas las pantallas) de la aplicación se ve un color diferente en el encabezado, y un titulo que solo tiene el apk limpio:
**Apk Limpia:** Color Rojo, tiene el titulo "Subscribed Subreddits"
**Apk modificada:** Color Fuscia, no tiene el titulo "Subscribed Subreddits"

3. En la pantalla principal, al dar click a "Front Page" redirige a otra página diferente:
**Apk Limpia:** Redirige a la página de Front Page
**Apk modificada:** Redirige a la página de All Subreddits

4. En la pantalla principal, al dar click a "All Subreddits" redirige a otra página diferente:
**Apk Limpia:** Redirige a la página de All Subreddits
**Apk modificada:** Redirige a la página de Front Page

5. En la pantalla principal, al dar click a "Announcements" se ve un número diferente de suscriptores:
**Apk Limpia:** 53,508,086 suscribers
**Apk modificada:** 53,508,087 suscribers

6. En la pantalla principal, al dar click a "askreddit" se ve un número diferente de suscriptores y los números de comentarios tambien cambian:
**Apk Limpia:** 26,848,586 suscribers
**Apk modificada:** 26,848,570 suscribers

7. En la pantalla principal, al dar click a "askreddit" se ve un número diferente de suscriptores y los números de comentarios tambien cambian:
**Apk Limpia:** 26,848,586 suscribers
**Apk modificada:** 26,848,570 suscribers

8. En la pantalla principal, al dar click a "diy" se ve un número diferente de suscriptores:
**Apk Limpia:** 17,119,809 suscribers
**Apk modificada:** 17,119,803 suscribers

9. En la pantalla principal, al dar click a "earthporn" se ve un número diferente de suscriptores:
**Apk Limpia:** 19,445,354 suscribers
**Apk modificada:** 19,445,355 suscribers

10. En la pantalla principal, al dar click a "food" se ve un número diferente de suscriptores:
**Apk Limpia:** 17,945,544 suscribers
**Apk modificada:** 17,945,547 suscribers

11. En la pantalla principal, al dar click a "funny" se ven algunos numeros de comentarios diferentes:
**Apk Limpia:** 141 y 532 comentarios
**Apk modificada:** 143 y 534 comentarios

12. En la pantalla principal, al dar click a "getmotivated" se ve un número diferente de suscriptores:
**Apk Limpia:** 15,750,899 suscribers
**Apk modificada:** 15,750,901 suscribers

13. En la pantalla principal, al dar click a "gifs" se ve un número diferente de suscriptores:
**Apk Limpia:** 19,657,213 suscribers
**Apk modificada:** 19,657,217 suscribers

14. En la pantalla principal, al dar click a "jokes" se ve un número diferente de suscriptores:
**Apk Limpia:** 18,000,115 suscribers
**Apk modificada:** 18,000,112 suscribers

15. En la pantalla principal, al dar click a "lifeprotips" se ve un número diferente de suscriptores:
**Apk Limpia:** 14,420,031 suscribers
**Apk modificada:** 14,420,032 suscribers

16 . En la pantalla principal, al dar click a "mildlyinteresting" se ve un número diferente de suscriptores:
**Apk Limpia:** 17,187,403 suscribers
**Apk modificada:** 17,187,389 suscribers

17. En la pantalla principal, al dar click a "music" se ve un número diferente de suscriptores y los números de comentarios tambien cambian:
**Apk Limpia:** 22,785,470 suscribers
**Apk modificada:** 22,785,463 suscribers

18. En la pantalla principal, al dar click a "news" se ve un número diferente de suscriptores y los números de comentarios tambien cambian:
**Apk Limpia:** 20,076,347 suscribers
**Apk modificada:** 20,076,352 suscribers

19. En la pantalla principal, al dar click a "personalfinance" se ve un número diferente de suscriptores:
**Apk Limpia:** 14,139,690 suscribers
**Apk modificada:** 14,139,688 suscribers

20. En la pantalla principal, al dar click a "pics" se ve un número diferente de suscriptores:
**Apk Limpia:** 24,054,160 suscribers
**Apk modificada:** 24,054,158 suscribers


21. En la pantalla principal, al dar click a "space" se ve un número diferente de suscriptores:
**Apk Limpia:** 16,520,459 suscribers
**Apk modificada:** 16,520,458 suscribers

22. En la pantalla principal, al dar click a "television" se ve un número diferente de suscriptores y los números de comentarios tambien cambian:
**Apk Limpia:** 16,230,455 suscribers
**Apk modificada:** 16,230,456 suscribers

23. En la pantalla principal, al dar click a "upliftingnews" se ve un número diferente de suscriptores:
**Apk Limpia:** 16,538,626 suscribers
**Apk modificada:** 16,538,623 suscribers

24. En la pantalla principal, al dar click a "videos" se ve un número diferente de suscriptores:
**Apk Limpia:** 22,348,229 suscribers
**Apk modificada:** 22,348,231 suscribers

25. En la pantalla principal, al dar click a "worldnews" se ve un número diferente de suscriptores y los números de comentarios tambien cambian:
**Apk Limpia:** 23,377,145 suscribers
**Apk modificada:** 23,377,140 suscribers

26. En la pantalla principal, al dar click a "writingprompts" se ve un número diferente de suscriptores:
**Apk Limpia:** 14,286,588 suscribers
**Apk modificada:** 14,286,587 suscribers

27. En la pantalla principal, en las punticos de arriba a la derecha, al dar click en "Accounts" no aparece el pop up:
**Apk Limpia:** Aparece el pop up de "Reddits Accounts"
**Apk modificada:** No aparece el pop up de "Reddits Accounts"

28. En la pantalla principal, en las punticos de arriba a la derecha, al dar click en "Themes" aparece el pop up de "Reddits Accounts":
**Apk Limpia:** Aparece el pop up "Theme"
**Apk modificada:** Aparece el pop up "Reddits Accounts"

29. En Settings - Appearance, no aparece el valor en varias propiedades:
**Apk Limpia:** Black, Normal
**Apk modificada:** No aparecen

30. En Settings - Behaviour, no aparece el valor en varias propiedades:
**Apk Limpia:** Hot, Best, Toggle Collapse, Action Menu
**Apk modificada:** No aparecen

31. En Settings - Behaviour, cuando se intenta volver atrás se detiene la aplicación y se sale:
**Apk Limpia:** Vuelve a la pantalla principal
**Apk modificada:** RedReader has stopped

32. En Settings - Cache, no aparece el valor en varias propiedades:
**Apk Limpia:** 1 week, 1 day
**Apk modificada:** No aparecen

33. En Settings - Menus, en "Post Context Menu Items" hay un check diferente:
**Apk Limpia:** View in External Browser
**Apk modificada:** View in MISO4208 Browser

34. En Settings - Menus, en "Post Toolbar Items" hay un check diferente:
**Apk Limpia:** View in External Browser
**Apk modificada:** View in MISO4208 Browser

35. En Settings - Menus, en "Link Context Menu Items" hay un check diferente:
**Apk Limpia:** View in External Browser
**Apk modificada:** View in MISO4208 Browser

36. En Settings - Menus, en "Subreddit Context Menu Items" hay un check diferente:
**Apk Limpia:** View in External Browser
**Apk modificada:** View in MISO4208 Browser

37. En Settings - Menus, cuando se intenta volver atrás se detiene la aplicación y se sale:
**Apk Limpia:** Vuelve a la pantalla principal
**Apk modificada:** RedReader has stopped

38. En Settings - About, están invertidas dos opciones:
**Apk Limpia:** aparece primero What's New, luego License
**Apk modificada:** aparece primero License, luego What's New

39. En Settings - About, al dar click en "What's New" se detiene la aplicación y se sale:
**Apk Limpia:** Sale la pantalla de "What's New"
**Apk modificada:** RedReader has stopped
