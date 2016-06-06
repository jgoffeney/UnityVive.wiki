
## Parenting and Positioning an Object

To attach an object to another a basic method is to use the _SetParent_ method for its _transform_.  

In this example I want the _newBall_ object to move with the _paddle_ object before I release it.  

```cs
newBall.transform.SetParent(paddle.transform);
``` 

When the _paddle_ object moves then _newBall_ object will follow it. However while the transform is parented _newBall_ will start at its original position which could result in odd behaviour.  So it is best to move the object to a position relative to the parent using _localTransform_.

The _transform_ attribute has both _position_ and _localPosition_ attributes.  The former is the position in world space relative to the origin (0,0,0).  The latter is its position relative to it parent which is great for attaching a child to a moving object (such as a ball while the player is swinging the paddle around).     

The following will set the ball's position 0.3 units along the positive Z axis relative to its parent.

```cs
Vector3 relativePosition = new Vector3(0, 0, 0.3f);
newBall.transform.localPosition = relativePosition;
```

This function is used to instantiate a new ball and then have it follow the _parent_ object at the distance specified by the _localPosition_ vector.

```cs
public void createParentedBall(GameObject parent, Vector3 localPosition)
{
    Debug.Log("Created Parented Ball");
    GameObject newBall = (GameObject)Instantiate(ballPrefab);
    newBall.GetComponent<Rigidbody>().isKinematic = true;
    newBall.transform.SetParent(parent.transform);  
    newBall.transform.localPosition = localPosition;
    addBall(newBall);
}
```

