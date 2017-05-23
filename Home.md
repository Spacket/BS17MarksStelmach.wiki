<br> Testen des Servers mit telnet1)
<br> Server kompilieren und als Hintergrundprozess starten:$ cc -o meinservermeinserver.cc$ meinserver&2)
<br> Nachschauen, ob der Server an dem vorgegeben Port auf Anfragen wartet:$ netstat–a |  grep4711tcp...*.4711...LISTEN3)
<br> telnet-Client starten, der mit dem Server kommuniziert:$ telnet<Name_des_Servers> 4711