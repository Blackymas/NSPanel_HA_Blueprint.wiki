In diesem Artikel sind Beispiele für Automationen zusammengestellt. beschreibt den Updatevorgang für den NSPanel Blueprint sowie das Display.   

Derzeit bietet HA nicht die Möglichkeit, Blueprints direkt über das UI upzudaten. Dies muss manuell bspw. über den File Editor geschehen.

Das Update des Displays kann über das UI erfolgen.

&nbsp;   

# Bestimmte Seite direkt aufrufen

Manchmal kann es Sinn machen, automatisch eine bestimmte Seite des Displays anzeigen zu lassen. Um dies zu tun, kann folgender Service genutzt werden:

```
service: esphome.nspanel_dev_send_command_printf
data:
  cmd: page home
```

Um bspw. direkt die Button Page 2 anzuzeigen, muss "home" durch "buttonpage02" ersetzt werden.

Folgende Seiten sind derzeit verfügbar:

![automation_1](./(DE)-Beispiele---Automationen.assets/automation_1.png)



------

