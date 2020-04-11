Puedes cambiar los ajustes del bot en `ajustes.json`

**Atención:**
- **Cuando descargues una nueva versión del bot NO conserves los ajustes (ya que pueden haber nuevos ajustes)**
- **Si borras alguna opción o le cambias el nombre ocurrirán errores.**
- **Es un archivo JSON, respeta la sintaxis (comillas, comas y otros caracteres) o ocurrirán errores.**
- **La lista de admins es un Array, ten en cuenta que todos los elementos tienen que terminar con una coma menos el último.**

## Documentación de los ajustes
````
"correo": "",                       - El correo de la cuenta de Epic para el bot.
"contrasena": "",                   - La contraseña de la cuenta de Epic para el bot.

"unirseinvitaciones": "True",       - Cuando está en False el bot sólo se une a las invitaciones de los admins
"aceptaramigos": "True",            - Cuando está en False el bot sólo acepta peticiones de amistad de los admins.
"depurar": "False",                 - Para nerds

"Admins": [                         - Los jugadores que estén en esta lista serán admins (Podrán ejecutar comandos y más…)
	"ElLondiuh",
	"Ninja",
	"Tfue"
]
````