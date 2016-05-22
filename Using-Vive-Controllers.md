This basic script is attached directly to a Vive Controller object and when the script loads get  


```cs

using UnityEngine;
using System.Collections;

//Script has to be attached to a Vive tracked object (controller)
[RequireComponent(typeof(SteamVR_TrackedObject))]

public class GamePaddle : MonoBehaviour {
    SteamVR_TrackedObject trackedObj;
    SteamVR_Controller.Device device;

    // Called when the script instance is being loaded.
    void Awake () {
        trackedObj = GetComponent<SteamVR_TrackedObject>();
    }

    // Called once per physics update
    void FixedUpdate()
    {
        //Get the current device
        device = SteamVR_Controller.Input((int)trackedObj.index);
    }

}

```