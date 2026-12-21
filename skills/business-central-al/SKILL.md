---
name: business-central-al
description: Guía para desarrollar extensiones de Business Central en AL (app.json, rangos de ID, objetos y extensiones, eventos, permisos, informes, API pages, pruebas, análisis de código, contenedores y registros parciales). Úsala al crear o revisar una extensión AL; no sustituye a la documentación de Microsoft.
license: MIT
---

# Extensiones de Business Central en AL

Resumen propio de documentación pública de Microsoft descargada el 21-12-2026. Cada apartado enlaza su fuente; lo que esas fuentes no cubren va marcado «sin comprobar». Los ejemplos usan una empresa ficticia, Acme, y el rango 50000-99999; no se han compilado.

Para revisar código existente, usa además `al-code-review` de [BCQuality](https://github.com/microsoft/BCQuality) si está instalado; si contradice a esta guía, manda BCQuality.

## Estructura: app.json, rangos de ID y prefijos

Fuentes: [JSON files](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files) y [Object ranges](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-object-ranges).

```json
{
  "id": "<GUID generado al crear el proyecto>",
  "name": "Acme Ventas",
  "publisher": "Acme",
  "version": "1.0.0.0",
  "idRanges": [{ "from": 50100, "to": 50149 }],
  "application": "<versión mínima de la aplicación>",
  "runtime": "18.0"
}
```

1. Obligatorios: `id`, `name`, `publisher`, `version` y un rango (`idRange` o `idRanges`, nunca los dos). Un objeto fuera del rango o dos rangos solapados dan error de compilación.
2. No cambies `id` en una app instalada: el runtime lo usa para ligar las tablas y los datos de las antiguas dejan de usarse. Cambiar `name` o `publisher` obliga a recompilar a las apps que dependen de la tuya.
3. La versión de `dependencies` es la mínima. System Application y Base Application van en `application`, no en `dependencies`; `platform` hace falta si usas objetos de sistema.
4. `runtime` 18.0 es la versión 2026 release wave 2; sin `runtime`, el compilador usa la mayor disponible. `target` es `Cloud` por defecto; `OnPrem` abre APIs restringidas y .NET Interop.
5. Marketplace exige además `brief`, `description`, `privacyStatement`, `EULA`, `help`, `url`, `logo` y `contextSensitiveHelpUrl`. `resourceExposurePolicy` tiene todo a `false` por defecto. No edites `rad.json` ni `snapshots.json`.

| Rango | Uso |
|---|---|
| 0-49.999 | Aplicación base. No se usa en extensiones |
| 50.000-99.999 | Personalizaciones por tenant, pruebas y formación (sandbox o Docker) |
| 100.000-999.999 | Localizaciones de Microsoft. Prohibido para partners |
| 1.000.000-69.999.999 | Programa RSP. Microsoft lo desaconseja a publishers nuevos |
| 70.000.000-74.999.999 | Apps de Marketplace. El que Microsoft recomienda pedir |

[Prefijos y sufijos](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/compliance/apptest-prefix-suffix), para no chocar con los nombres de otras extensiones:

- Tres caracteres exactos, al principio o al final. En Marketplace son obligatorios y se registran.
- En objetos tuyos van en el nombre del objeto, salvo que uses un namespace de dos niveles o más. Al extender un objeto de otro publisher van en cada campo, control, acción, grupo o valor que añadas.
- AppSourceCop encuentra los que faltan. El nombre de un objeto de extensión admite como mucho 30 caracteres.

Los ejemplos usan «Acme» por claridad; en una app real, un afijo de tres letras.

## Objetos y extensiones

Fuente: [Development in AL](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-dev-overview).

- Tablas guardan datos, páginas son la interfaz, codeunits llevan la lógica e informes definen datos y presentación. Archivos `.al`, uno por objeto. Para añadir campos o cambiar el comportamiento de un objeto estándar se usa un objeto de extensión (`tableextension`, `pageextension`, `reportextension`), por ejemplo `pageextension 50100 "Acme Customer List Ext" extends "Customer List"`.
- Usa `enum` en lugar de `Option`; con `Extensible = true` otras apps pueden ampliarlo. Sintaxis completa de `tableextension` y qué propiedades se pueden cambiar desde una extensión: sin comprobar en estas fuentes.

## Eventos en vez de tocar el estándar

Fuentes: [Events in AL](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-events-in-al) y [README de BCApps](https://github.com/microsoft/BCApps).

- Los eventos separan tu lógica de la del producto, así una actualización del estándar no obliga a reescribir la extensión.
- Tipos: `BusinessEvent`, `IntegrationEvent`, `InternalEvent`, `Global` (de sistema) y `Trigger` (los lanza el runtime en operaciones de tablas y páginas).
- Piezas: el publicador (método con firma y sin código), el código que lo lanza y uno o varios suscriptores. El publicador no sabe quién está suscrito. Los de negocio e integración se publican y lanzan a mano; los de trigger ya existen.
- Si falta un evento en el estándar, se pide en BCApps: evento de integración nuevo, cambio de visibilidad de una función, `Option` a `Enum` u otra mejora de extensibilidad. Busca antes si ya hay un issue igual.
- Sintaxis de [`IntegrationEvent`](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/attributes/devenv-integrationevent-attribute) y [`EventSubscriber`](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/attributes/devenv-eventsubscriber-attribute). La de `BusinessEvent`, sin comprobar.

```al
codeunit 50110 "Acme Delivery Mgt."
{
    procedure Close(var AcmeDelivery: Record "Acme Delivery")
    begin
        AcmeDelivery.Modify(true);
        OnAfterCloseDelivery(AcmeDelivery);
    end;

    [IntegrationEvent(false, false)]
    local procedure OnAfterCloseDelivery(var AcmeDelivery: Record "Acme Delivery")
    begin
    end;
}

codeunit 50111 "Acme Delivery Subscribers"
{
    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Acme Delivery Mgt.", OnAfterCloseDelivery, '', false, false)]
    local procedure NotifyOnAfterCloseDelivery(var AcmeDelivery: Record "Acme Delivery")
    begin
        // reacción al cierre
    end;
}
```

- Los [suscriptores](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-subscribing-to-events) de un evento se ejecutan sin orden garantizado: ninguno puede depender de otro. Desde 2023 release wave 1 el evento se escribe como identificador; antes, entre comillas simples.
- `GlobalVarAccess`, el segundo argumento de `IntegrationEvent`, va en `false`: pasa los datos por parámetros.

## Permisos

Fuente: [Permission set object](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-permissionset-object).

```al
permissionset 50100 "Acme Ventas"
{
    Assignable = true;
    Permissions =
        tabledata "Acme Sales Setup" = RIMD,
        tabledata Customer = R,
        codeunit "Acme Sales Mgt." = X;
}
```

- Con `Assignable = true` un administrador lo asigna desde la página Permission Sets; sin él, sirve de pieza para componer otros con `IncludedPermissionSets`. Para quitar permisos de otros conjuntos, [`ExcludedPermissionSets`](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-excludedpermissionsets-property).
- Nombre de 20 caracteres como máximo si es asignable y 30 si no; si te pasas, error AL0305.
- Extender un permission set suma permisos, así que una extensión puede elevar privilegios. Piensa en eso antes de dejar uno abierto a extensión.
- `al.generatePermissionSetForExtensionObjects` genera o actualiza el archivo de permisos con los objetos nuevos.

## Informes y layouts

Fuente: [Report object](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-report-object).

- Tres usos: analítico (consulta en pantalla), documento (impresión) y solo proceso (sin salida, con request page).
- Orden de secciones: propiedades, `dataset`, `requestpage`, `rendering` y código. El orden importa. Un informe puede tener varios layouts en `rendering`. Para cambiar uno estándar, `reportextension`.

| Layout | Para qué | Imprime desde la request page |
|---|---|---|
| Excel | Analíticos; lo puede montar un usuario sin código | No |
| RDL (`Type = RDLC`) | Documentos exactos al píxel; solo desarrolladores | Sí |
| Word | Documentos; algunos usuarios expertos lo editan | Sí |

- Textos fijos en `labels`; captions de campos del dataset con `IncludeCaption`.
- `AllowScheduling = true` permite programarlo; `DataAccessIntent = ReadOnly` deja leer de una réplica si existe. Una query como origen puede acelerar la lectura.
- La plataforma cancela el informe si pasa el límite de filas, de documentos combinados en Word o de tiempo.
- Para revisar el dataset: «Send to > Microsoft Excel Document (data only)».

## API pages

Fuente: [Developing a custom API](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-develop-custom-api).

```al
page 50120 "Acme API Delivery"
{
    PageType = API;
    APIPublisher = 'acme';
    APIGroup = 'logistics';
    APIVersion = 'v1.0';
    EntityName = 'delivery';
    EntitySetName = 'deliveries';
    ODataKeyFields = SystemId;
    SourceTable = "Acme Delivery";
    DelayedInsert = true;
    layout
    {
        area(content)
        {
            repeater(Group)
            {
                field(id; Rec.SystemId) { Editable = false; }
                field(status; Rec.Status) { }
            }
        }
    }
}
```

- URL resultante: `.../v2.0/<entorno>/api/acme/logistics/v1.0/companies(<id>)/deliveries`. `ODataKeyFields = SystemId`, un único GUID; con otra clave fallan Power Automate y Power Apps.
- Añade `EntityCaption` y `EntitySetCaption` (y captions en campos y enums) para que la API se pueda traducir. La fuente pone además `Extensible = false`.
- Enums, no options: un option sale como texto en los metadatos y un enum, con sus valores.
- Subpáginas con `part` y `SubPageLink` sobre `SystemId`; `Multiplicity = ZeroOrOne` para 1-1. Así funcionan la inserción profunda y `$expand`.
- `InsertAllowed`, `ModifyAllowed` y `DeleteAllowed` limitan operaciones. `ODataEDMType` está obsoleto. La página API Overview lista las APIs publicadas en el entorno.

## Pruebas

Fuentes: [Testing the application](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-testing-application) y [README de AL-Go](https://github.com/microsoft/AL-Go).

- Codeunits con `Subtype = Test` en una app de pruebas aparte (AL-Go tiene el escenario «Add a test app»). Un codeunit `Subtype = TestRunner` las ejecuta, con `OnBeforeTestRun` y `OnAfterTestRun`.
- `TestPage` y `TestRequestPage` simulan páginas sin interfaz. Los handlers (por ejemplo `ConfirmHandler`) contestan por el usuario; desde un test runner, un diálogo sin handler hace fallar la prueba.
- `AssertError` comprueba que algo falla y `GetLastErrorText` da el mensaje. Solo en código de prueba.
- Prepara, ejecuta y valida. Casos buenos y de error, sin intervención del usuario y dejando el sistema como estaba. Datos aleatorios salvo que haga falta un valor fijo; la librería Any de BCApps genera siempre la misma serie y permite reproducir fallos. Menos de 2 minutos y como mucho 100 métodos por codeunit.
- Dónde: nunca en producción online; en sandbox, pocas y cortas (ningún método de más de 15 minutos, una o dos horas al día); para muchas pruebas o CI/CD, contenedor.
- Cada método de prueba lleva [`[Test]`](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/attributes/devenv-test-attribute) y es global, sin `local`. Librería de aserciones: sin comprobar.

## Análisis de código

Fuente: [The code analysis tool](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-using-code-analysis-tool).

- En la configuración de VS Code: `"al.enableCodeAnalysis": true` y en `al.codeAnalyzers` la lista, por ejemplo `"${CodeCop}", "${PerTenantExtensionCop}", "${UICop}"`.
- CodeCop aplica las guías de estilo de AL, PerTenantExtensionCop las reglas de apps por tenant, AppSourceCop las de Marketplace y UICop las del cliente web.
- Corre en segundo plano; `Ctrl+Shift+B` analiza el proyecto entero y deja los avisos en Output.
- Silenciar avisos: `suppressWarnings` en `app.json` o `#pragma` en un trozo de código, y solo con motivo. `internalsVisibleTo` da aviso en PTECop y AppSourceCop.
- Desde 2026 release wave 2 los analizadores están en `bin`, no en `bin/Analyzers`: revisa scripts que los carguen por ruta.
- AL-Go puede revisar PR con Copilot usando las reglas de BCQuality. Formato de los ruleset: sin comprobar.

## Publicar y contenedores

Fuentes: [Development in AL](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-dev-overview), [README de navcontainerhelper](https://github.com/microsoft/navcontainerhelper) y [README de AL-Go](https://github.com/microsoft/AL-Go).

- La extensión se compila en un `.app` que se despliega en el servidor. En VS Code, `Ctrl+F5` (o Run Without Debugging) publica y ejecuta. BcContainerHelper es un módulo de PowerShell para contenedores de Business Central en Docker. Pide Windows en modo contenedores de Windows y se recomiendan 16 GB. Mejor aislamiento por proceso; Hyper-V solo si hace falta, como en Windows 10.

```powershell
Install-Module BcContainerHelper -Force
$url = Get-BCArtifactUrl -Select Latest -Type OnPrem -Country w1
New-BcContainer -accept_eula -artifactUrl $url -Credential (Get-Credential) -auth UserPassword
```

- Si una ejecución se corta, borra solo su contenedor: `Remove-BcContainer -containerName <nombre>`. `Get-BcContainers | Remove-BcContainer` los borra todos, con sus datos: no lo uses en un equipo con más contenedores.
- AL-Go para GitHub monta CI/CD desde dos plantillas, AL-Go-PTE (por tenant) y AL-Go-AppSource, con escenarios para desplegar en sandbox, crear releases, desplegar a mano en producción y publicar en AppSource.
- `launch.json` y pasos exactos para publicar en un tenant online: sin comprobar en estas fuentes.

## Registros parciales (SetLoadFields)

Fuente: [Using partial records](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-partial-records).

```al
procedure AcmeTotalEntregas(): Decimal
var
    AcmeDelivery: Record "Acme Delivery";
    Total: Decimal;
begin
    AcmeDelivery.SetLoadFields(Amount);
    if AcmeDelivery.FindSet() then
        repeat
            Total += AcmeDelivery.Amount;
        until AcmeDelivery.Next() = 0;
    exit(Total);
end;
```

- `SetLoadFields` va antes de `Get`, `Find` o `Next`. `AddLoadFields` añade sin borrar lo anterior; `SetLoadFields()` sin parámetros o `Reset` vuelven a cargarlo todo.
- Donde más se gana es con extensiones de tabla: si no cargas ninguno de sus campos, no entran en el join. Solo para leer: insertar, borrar, renombrar, `TransferFields` o copiar a temporal necesitan todos los campos y fuerzan otra carga. Leer un campo no cargado dispara una carga JIT (otro `Get`). Pide de entrada todo lo que vayas a usar y pasa el registro con `var`.
- En informes solo se cargan los campos de las columnas: si un trigger usa otro, `AddLoadFields` en `OnPreDataItem`. En páginas OData, en `OnOpenPage`: definir `OnFindRecord` desactiva los registros parciales en List y ListPart.

## Errores frecuentes

Fuentes: las de cada apartado, sobre todo [JSON files](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files), [Using partial records](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-partial-records) y [Permission set object](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-permissionset-object).

| Síntoma | Causa y arreglo |
|---|---|
| Error de compilación por ID | Objeto fuera de `idRanges` o rangos solapados |
| Datos «perdidos» tras reinstalar | Se cambió el `id` de `app.json` |
| AL0305 | Nombre de permission set demasiado largo (20 si es asignable) |
| «Inconsistent read of field(s)» o «JIT loading of field(s) ... failed» | Carga JIT tras un cambio o borrado de otro usuario; carga los campos de entrada |
| Lista sin registros parciales | `OnFindRecord` u `OnNextRecord` en una List o ListPart los desactivan |
| Power Automate no ve la API | `ODataKeyFields` no es un único GUID |
| Prueba que falla sin motivo aparente | Diálogo sin handler al ejecutar desde el test runner |

## Lista final

Fuente: [Development in AL](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-dev-overview) y los enlaces de cada apartado.

- [ ] `app.json` con `id` estable, rango en 50000-99999 (o el asignado) y `runtime` acorde al entorno.
- [ ] Nada editado en objetos estándar: extensiones y eventos (si falta uno, petición en BCApps); enums en lugar de options; API pages con `SystemId` como clave.
- [ ] Permission set asignable con todos los objetos nuevos; informes con el layout adecuado.
- [ ] App de pruebas aparte, sin diálogos sin handler, ejecutada en contenedor o CI.
- [ ] CodeCop y el analizador del tipo de app activos; `SetLoadFields` en bucles de lectura, nunca antes de insertar o borrar.
- [ ] Lo marcado «sin comprobar», mirado en la documentación oficial antes de usarlo.
