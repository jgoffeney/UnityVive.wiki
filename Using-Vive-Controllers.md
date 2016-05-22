This basic script is attached directly to a Vive Controller object.  When the script starts it gets a reference to the tracked object it is attached to (the controller).  Then once per physics update get the current state of the controller to use to determine which buttons have been interacted with or the position of the controller in space or anything else related to the controller at a given time. 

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