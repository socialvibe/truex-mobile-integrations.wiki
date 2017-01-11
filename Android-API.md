## AdRenderer Methods

> `import com.truex.adrenderer.TruexAdRenderer;`

### constructor()

`new TruexAdRenderer(Context context);`

| Name    | Description                                                     |
|:--------|:----------------------------------------------------------------|
| context | The activity that will be responsible for running the renderer. |


### init()

`void init(String creativeURL, JSONObject adParameters, String slotType)`

Fetches the ad unit based on the creative URL, ad parameters and slot type.

| Name         | Description                                                                   |
|:-------------|:------------------------------------------------------------------------------|
| creativeURL  | The JavaScript asset URL that will be used to control the ad.                 |
| adParameters | The parameters used to configure the ad.                                      |
| slotType     | The type of the current ad pod. Use MIDROLL or PREROLL from **AD CONSTANTS**. |


### start()

`void start(ViewGroup viewGroup)`

Start should be called after `init()` and when the base view is prepped and ready to show an ad.

| Name      | Description                                             |
|:----------|:--------------------------------------------------------|
| viewGroup | The parent ViewGroup that will contain the TruexAdView. |

### stop()

`void stop()`

Programmatically stop the ad by calling the stop method on the TruexAdRenderer.

### pause()

`void pause()`

Programmatically pause the ad by calling the pause method on the TruexAdRenderer.

### resume()

`void resume()`

Programmatically resume the ad by calling the resume method on the TruexAdRenderer.

### addEventListener()

`void addEventListener(String eventName, IEventHandler handler)`

Subscribe to events published by the renderer.

| Name      | Description                                                                     |
|:----------|:--------------------------------------------------------------------------------|
| eventName | The event to subscribe to. Refer to **EVENT CONSTANTS** for the list of events. |
| handler   | The event handler. Refer to the **IEventHandler interface** for details.        |

### removeEventListener()

`void removeEventListener(String eventName, IEventHandler handler)`

Unsubscribe to events published by the renderer.  
See **addEventListener** for the explanation of the parameters.

## Interfaces

### IEventEmitter

Interface for an event emitter.

```java
public interface IEventEmitter {
    void emit(String name, Map<String, ?> data);
    void addEventListener(String name, IEventHandler handler);
    void removeEventListener(String name, IEventHandler handler);
}
```

### IEventHandler

```java
public interface IEventHandler {
    void handleEvent(Map<String, ?> data);
}
```

| Name            | Description                                        |
|:----------------|:---------------------------------------------------|
| data (optional) | Contains data that is emitted by an IEventEmitter. |



## Renderer Constants

> `import com.truex.adrenderer.TruexAdRendererConstants;`

### Ad Constants

Access via prefix: `TruexAdRenderer.NAME_OF_SLOT`

| Name    | Type   |
|---------|--------|
| MIDROLL | String |
| PREROLL | String |

### Event Constants

Access via prefix: `TruexAdRenderer.NAME_OF_EVENT`

| Name             | Type   |
|:-----------------|:-------|
| AD_STARTED       | String |
| AD_COMPLETED     | String |
| AD_ERROR         | String |
| NO_ADS_AVAILABLE | String |
| AD_FREE_POD      | String |
| POPUP_WEBSITE    | String |







