Puedes cambiar los ajustes del bot en `ajustes.json`

**Atención:**
- **Cuando descargues una nueva versión del bot NO conserves los ajustes (ya que pueden haber nuevos ajustes)**
- **Si borras alguna opción o le cambias el nombre ocurrirán errores.**
- **Es un archivo JSON, respeta la sintaxis (comillas, comas y otros caracteres) o ocurrirán errores.**
- **La lista de admins es un Array, ten en cuenta que todos los elementos tienen que terminar con una coma menos el último.**

## Documentación de los ajustes
````json
"correo": "",                       - El correo de la cuenta de Epic para el bot.
"contrasena": "",                   - La contraseña de la cuenta de Epic para el bot.

"estado": "",                       - La presencia que aparecerá junto con el nombre.
"sala_privacidad": "",              - Define la privacidad de la sala del bot (no la tuya).
"plataforma": "",                   - La plataforma que tendrá el bot: WIN, MAC, PSN, XB, NS, IOS o AND (son acrónimos).
"nivel_pase": "",                   - Determina el nivel del pase del bot.

"skin_id": "",                      - Determina la skin que tendrá el bot al unirse a una sala.
"mochila_id": "",                   - Determina la mochila que tendrá el bot al unirse a una sala.
"emote_id": "",                     - Determina el emote que tendrá el bot al unirse a una sala.
"escudo": "",                       - El estandarte que tendrá el bot.
"escudo_color": "",                 - El color de estandarte que tendrá el bot.

"prefijo": "",                      - Determina el prefijo de los comandos.
"unirseinvitaciones": true,         - Cuando está en False el bot sólo se une a las invitaciones de los admins.
"aceptaramigos": true,              - Cuando está en False el bot sólo acepta peticiones de amistad de los admins.
"depurar": false,                   - Activa funciones y comandos de depuración.
"depurar_respuestas": false,        - Para nerds.
                                    - Los jugadores que estén en esta lista serán admins (Podrán ejecutar comandos y más).
"Admins": [                         
	"ElLondiuh",
	"Ninja",
	"Tfue"
]
````