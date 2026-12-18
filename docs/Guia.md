# Guía de not_notify

## Instalación

Copia `not_notify.inc` en la ruta de includes del compilador.

```pawn
#include <a_samp>

// Configuración opcional antes del #include:
#define MAX_NORMAL_NOTIFY        5
#define MAX_NOTIFY_SUPPLIES      3
#define MAX_NOTIFY_ADS           2
#define MAX_NOTIFY_MESSAGES      4
#define MAX_NOTIFY_LOW_MESSAGES  3

#include <not_notify>
```

## Elegir un canal

| Crear | Actualizar | Retirar |
|---|---|---|
| `ShowNotify` | `UpdateNotifyText` | `DestroyNotify` |
| `ShowNotifySupplies` | `UpdateSupplyText` | `DestroySupply` |
| `ShowNotifyADS` | `UpdateAdsText` | `DestroyAds` |
| `ShowMessage` | `UpdateMessageText` | `DestroyMessageManual` |
| `ShowLowMessage` | `UpdateLowMessageText` | `DestroyLowMessageManual` |

Guarda el ID por jugador y canal. El valor 0 es válido. Si recibes -1, omite la actualización. En `ShowNotify` la duración se expresa en milisegundos. Pasa una variable al destruir el aviso porque el ID se recibe por referencia.

## Ejemplo de actualización

```pawn
new aviso = ShowNotify(playerid, "Taller", "Reparando", 5000);
if (aviso != -1)
{
    UpdateNotifyText(playerid, aviso, "Taller", "Reparacion en curso");
}
```

Deja que el temporizador lo retire o usa `DestroyNotify` antes de su vencimiento. Evita guardar un ID vencido para utilizarlo en otra operación.

## Recursos

[Ejemplo completo](https://github.com/by-not/not_notify/blob/main/test.pwn) · [Referencia y configuración](https://github.com/by-not/not_notify/blob/main/README.es.md)
