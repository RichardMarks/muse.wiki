## New Input System Player Controller

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;

[Serializable]
public class PlayerInput
{
    public Vector2 MoveInputVector;
    public Vector2 LookInputVector;
    public bool JumpInputPressed;
    public bool RunInputPressed;
    public bool RecenterCameraInputPressed;


    private bool _jumpInputDown;
    private bool _runInputDown;
    private bool _recenterCameraInputDown;

    public bool JumpInputWasPressed {
        get
        {
            if (JumpInputPressed && !_jumpInputDown)
            {
                _jumpInputDown = true;
            }
            else if (_jumpInputDown && !JumpInputPressed)
            {
                _jumpInputDown = false;
            }
            return _jumpInputDown;
        }
    }
    public bool RunInputWasPressed
    {
        get
        {
            if (RunInputPressed && !_runInputDown)
            {
                _runInputDown = true;
            }
            else if (_runInputDown && !RunInputPressed)
            {
                _runInputDown = false;
            }
            return _runInputDown;
        }
    }

    public bool RecenterCameraInputWasPressed
    {
        get
        {
            if (RecenterCameraInputPressed && !_recenterCameraInputDown)
            {
                _recenterCameraInputDown = true;
            }
            else if (_recenterCameraInputDown && !RecenterCameraInputPressed)
            {
                _recenterCameraInputDown = false;
            }
            return _recenterCameraInputDown;
        }
    }
}

public class PlayerCharacter : MonoBehaviour
{
    [SerializeField] private float jumpHeight = 2.0f;
    [SerializeField] private float jumpAirTimeSeconds = 0.5f;
    [SerializeField] private float turnSpeed = 12.0f;
    [SerializeField] private float cameraYawSpeed = 8.0f;
    [SerializeField] private float cameraPitchSpeed = 4.0f;
    [SerializeField] private float cameraPitchMin = -10.0f;
    [SerializeField] private float cameraPitchMax = 89.0f;
    [SerializeField] private float accel = 10.0f;
    [SerializeField] private float speed = 5.0f;
    [SerializeField] private float runSpeed = 13.0f;
    [SerializeField] private float runAccel = 11.5f;

    [SerializeField] private Transform model;
    [SerializeField] private Transform springArm;

    private float _jumpVelocity = 0.0f;
    private float _jumpGravity = 0.0f;
    private bool _isRecentering = false;

    private CharacterController _characterController;
    private Vector3 _velocity = Vector3.zero;

    private PlayerInputActions _playerInputActions;
    [SerializeField] private PlayerInput _playerInput;

    private float _springArmYaw;
    private float _springArmPitch;

    private static float CalculateTimeToApex(float jumpAirTimeSeconds)
    {
        return jumpAirTimeSeconds * 0.5f;
    }

    private static float CalculateJumpVelocity(float jumpHeight, float timeToApex)
    {
        return (2.0f * jumpHeight) / timeToApex;
    }

    private static float CalculateJumpGravity(float jumpHeight, float timeToApex)
    {
        return (-2.0f * jumpHeight) / Mathf.Pow(timeToApex, 2.0f);
    }

    private void Awake()
    {
        var timeToApex = CalculateTimeToApex(jumpAirTimeSeconds);
        _jumpVelocity = CalculateJumpVelocity(jumpHeight, timeToApex);
        _jumpGravity = CalculateJumpGravity(jumpHeight, timeToApex);

        _characterController = GetComponent<CharacterController>();

        _playerInputActions = new PlayerInputActions();
        _playerInput = new PlayerInput();

        _playerInputActions.Locomotion.Move.started += HandleMoveInputAction;
        _playerInputActions.Locomotion.Move.performed += HandleMoveInputAction;
        _playerInputActions.Locomotion.Move.canceled += HandleMoveInputAction;

        _playerInputActions.Locomotion.Jump.started += HandleJumpInputAction;
        _playerInputActions.Locomotion.Jump.performed += HandleJumpInputAction;
        _playerInputActions.Locomotion.Jump.canceled += HandleJumpInputAction;

        _playerInputActions.Locomotion.Run.started += HandleRunInputAction;
        _playerInputActions.Locomotion.Run.performed += HandleRunInputAction;
        _playerInputActions.Locomotion.Run.canceled += HandleRunInputAction;

        _playerInputActions.Camera.Look.started += HandleLookInputAction;
        _playerInputActions.Camera.Look.performed += HandleLookInputAction;
        _playerInputActions.Camera.Look.canceled += HandleLookInputAction;

        _playerInputActions.Camera.RecenterCamera.started += HandleRecenterCameraInputAction;
        _playerInputActions.Camera.RecenterCamera.performed += HandleRecenterCameraInputAction;
        _playerInputActions.Camera.RecenterCamera.canceled += HandleRecenterCameraInputAction;

        // convert the camera speed values to degrees
        cameraPitchSpeed = Mathf.Rad2Deg * cameraPitchSpeed;
        cameraYawSpeed = Mathf.Rad2Deg * cameraYawSpeed;
    }

    private void HandleMoveInputAction(InputAction.CallbackContext context)
    {
        _playerInput.MoveInputVector = context.ReadValue<Vector2>();
    }

    private void HandleJumpInputAction(InputAction.CallbackContext context)
    {
        _playerInput.JumpInputPressed = context.ReadValueAsButton();
    }

    private void HandleRunInputAction(InputAction.CallbackContext context)
    {
        _playerInput.RunInputPressed = context.ReadValueAsButton();
    }

    private void HandleLookInputAction(InputAction.CallbackContext context)
    {
        _playerInput.LookInputVector = context.ReadValue<Vector2>();
    }

    private void HandleRecenterCameraInputAction(InputAction.CallbackContext context)
    {
        _playerInput.RecenterCameraInputPressed = context.ReadValueAsButton();
    }

    private void OnEnable()
    {
        _playerInputActions?.Enable();
    }

    private void OnDisable()
    {
        _playerInputActions?.Disable();
    }

    private static float ClampPitch(float pitch, float lo, float hi)
    {
        if (pitch < -360)
        {
            pitch += 360;
        }
        
        if (pitch > 360)
        {
            pitch -= 360;
        }

        pitch = Mathf.Clamp(pitch, lo, hi);

        return pitch;
    }

    private void HandleCameraRotation()
    {
        var horizontalInput = _playerInput.LookInputVector.x;
        var verticalInput = _playerInput.LookInputVector.y;
        var lookInput = new Vector2(horizontalInput, verticalInput);

        _springArmYaw += lookInput.x * cameraYawSpeed * Time.deltaTime;
        _springArmPitch += -lookInput.y * cameraPitchSpeed * Time.deltaTime;
        _springArmPitch = ClampPitch(_springArmPitch, cameraPitchMin, cameraPitchMax);

        var rot = Quaternion.Euler(_springArmPitch, _springArmYaw, 0.0f);
        springArm.rotation = rot;
    }

    private void RecenterCamera()
    {
        var desiredYaw = Quaternion.LookRotation(model.forward, Vector3.up).eulerAngles.y;

        _springArmYaw = Mathf.LerpAngle(_springArmYaw, desiredYaw, 0.35f);

        var rot = Quaternion.Euler(_springArmPitch, _springArmYaw, 0.0f);
        springArm.rotation = rot;
    }

    private IEnumerator ResetRecentering()
    {
        yield return new WaitForSeconds(0.36f);
        _isRecentering = false;
    }

    private void LateUpdate()
    {
        HandleCameraRotation();
        if (_isRecentering)
        {
            RecenterCamera();
        }
    }

    private void Update()
    {
        

        if (_playerInput.RecenterCameraInputWasPressed)
        {
            _isRecentering = true;
            _ = StartCoroutine(ResetRecentering());
        }
        

        if (!_characterController.isGrounded)
        {
            _velocity.y += _jumpGravity * Time.deltaTime;
            if (_velocity.y < 0.0f)
            {
                if (!_playerInput.JumpInputPressed)
                {
                    _velocity.y += 2.0f * _jumpGravity * Time.deltaTime;
                }
            }
            _velocity.y = Mathf.Max(_velocity.y, -20.0f);
        }

        if (_playerInput.JumpInputWasPressed && _characterController.isGrounded)
        {
            _velocity.y = _jumpVelocity;
        }

        var horizontalInput = _playerInput.MoveInputVector.x;
        var verticalInput = _playerInput.MoveInputVector.y;
        var inputDir = new Vector2(horizontalInput, verticalInput);
        var inputDir3 = new Vector3(inputDir.x, 0.0f, inputDir.y);
        var direction = Quaternion.AngleAxis(springArm.rotation.eulerAngles.y, Vector3.up) * inputDir3;
        var hSpeed = speed;
        var hAccel = accel;

        if (_playerInput.RunInputPressed)
        {
            hSpeed = runSpeed;
            hAccel = runAccel;
        }

        var yVel = _velocity.y;
        _velocity.y = 0.0f;
        _velocity = Vector3.Lerp(_velocity, direction * hSpeed, hAccel * Time.deltaTime);
        _velocity.y = yVel;

        if (_velocity != Vector3.zero)
        {
            _characterController.Move(Time.deltaTime * _velocity);
        }

        if (inputDir3 != Vector3.zero)
        {
            var yy = Quaternion.LookRotation(inputDir3).eulerAngles.y;
            model.rotation = Quaternion.Euler(
                model.rotation.eulerAngles.x,
                Mathf.LerpAngle(model.rotation.eulerAngles.y, yy + springArm.rotation.eulerAngles.y, turnSpeed * Time.deltaTime),
                model.rotation.eulerAngles.z
            );
        }
    }
}
```


## Spring Arm

```csharp
using UnityEngine;

#if UNITY_EDITOR || UNITY_EDITOR_64
using UnityEditor;
#endif

[ExecuteAlways]
public class SpringArm3D : MonoBehaviour
{
    #region Inspector Configurable Properties
    [Header("Spring Arm")]
    [SerializeField] private float springLength;
    [SerializeField] private float margin;

    [Space(10)]
    [Header("Target")]
    [SerializeField] private Transform targetTransform;
    [SerializeField] private Vector3 targetOffset;

    [Space(10)]
    [Header("Camera")]
    [SerializeField] private Transform cameraTransform;
    [SerializeField] private Vector3 cameraOffset;
    [SerializeField] private float cameraLagTime = 0.2f;

    [Space(10)]
    [Header("Collision")]
    [SerializeField] private bool doCollisionTest = true;
    [SerializeField] private LayerMask collisionLayerMask;

    [SerializeField] private bool doSphereTest = true;
    [SerializeField] private float probeSize = 0.125f;
    #endregion

    #region Internal Properties
    private Vector3 rayCastStart;
    private Vector3 rayCastEnd;
    private Vector3 targetCameraPosition;
    private Vector3 dampVelocity;
    private readonly RaycastHit[] hitResults = new RaycastHit[10];
    #endregion

    #region Unity Lifecycle Methods
    private void Start()
    {
        AssignCameraTransform();
        
        RecalculateRayCastPoints();

        MoveSpringArmToStartPosition();
    }

    private void Update()
    {
        RecalculateRayCastPoints();

        MoveSpringArmToStartPosition();

        DoCollisionTest();

        MoveCameraToEndPosition();
    }
    #endregion

    #region Camera Assignment
    private void AssignCameraTransform()
    {
        if (cameraTransform != null)
        {
            return;
        }

        if (transform.childCount == 0)
        {
            if (Camera.main != null)
            {
                cameraTransform = Camera.main.transform;
            }
        }
        else
        {
            cameraTransform = transform.GetChild(0);
        }
    }
    #endregion

    #region RayCast Coordinate Calculations
    private Vector3 CalculateRayCastStartPosition()
    {
        return targetTransform.position + targetOffset;
    }

    private Vector3 CalculateRayCastEndPosition()
    {
        return (targetTransform.position + targetOffset) - transform.forward * springLength;
    }

    private void RecalculateRayCastPoints()
    {
        rayCastStart = CalculateRayCastStartPosition();

        rayCastEnd = CalculateRayCastEndPosition();
    }
    #endregion

    #region Position Updates
    private void MoveSpringArmToStartPosition()
    {
        transform.position = rayCastStart;
    }

    private void MoveCameraToEndPosition()
    {
        
        var targetPosition = targetCameraPosition + cameraOffset;

        cameraTransform.position = Vector3.SmoothDamp(cameraTransform.position, targetPosition, ref dampVelocity, cameraLagTime);
    }
    #endregion

    #region Collision Testing
    private void DoCollisionTest()
    {
        targetCameraPosition = rayCastEnd;

        if (!doCollisionTest)
        {
            return;
        }

        if (!doSphereTest)
        {
            if (Physics.Linecast(rayCastStart, rayCastEnd, out RaycastHit hit, collisionLayerMask))
            {
                targetCameraPosition = hit.point + (transform.forward * margin);
            }
            return;
        }

        var rayDirection = (rayCastEnd - rayCastStart).normalized;
        var ray = new Ray(rayCastStart, rayDirection);

        var numHits = Physics.SphereCastNonAlloc(ray, probeSize * 0.5f, hitResults, springLength, collisionLayerMask, QueryTriggerInteraction.Ignore);

        if (numHits > 0)
        {
            var minimumDistance = springLength;

            for (int i = 0; i < numHits; i++)
            {
                var hit = hitResults[i];

                if (!hit.collider)
                {
                    continue;
                }

                var distanceToHit = Vector3.Distance(hit.point, rayCastStart);

                if (distanceToHit < minimumDistance)
                {
                    minimumDistance = distanceToHit;
                }
            }

            targetCameraPosition = (transform.forward * margin) + rayCastStart + (rayDirection * minimumDistance);
        }
    }
    #endregion


    #region Editor Debugging

#if UNITY_EDITOR || UNITY_EDITOR_64
    [Space(10)]
    [Header("Debugging")]
    [SerializeField] private bool visualDebuggingEnabled = false;
    [SerializeField] private bool visualDebuggingOnlySelected = true;

    [Space(10)]
    [Header("Visuals Options")]
    [SerializeField] private bool showRay = false;
    [SerializeField] private bool showArmEndpoints = false;
    [SerializeField] private bool showCollisionPoint = false;

    [Space(10)]
    [Header("Visuals Colors")]
    [SerializeField] private Color rayColor = Color.white;
    [SerializeField] private Color armStartColor = Color.green;
    [SerializeField] private Color armEndColor = Color.blue;
    [SerializeField] private Color collisionPointColor = Color.red;

    [Space(10)]
    [Header("Visuals Sizes")]
    [SerializeField, Range(0.01f, 8.0f)] private float rayLineWidth = 4.0f;
    [SerializeField] private float endpointSize = 0.25f;
    [SerializeField] private float collisionPointSize = 0.25f;

    private void OnValidate()
    {
        RecalculateRayCastPoints();
        MoveSpringArmToStartPosition();
    }

    private void OnDrawGizmosSelected()
    {
        if (visualDebuggingOnlySelected)
        {
            DrawVisualDebugging();
        }
    }

    private void OnDrawGizmos()
    {
        if (!visualDebuggingOnlySelected)
        {
            DrawVisualDebugging();
        }
    }

    private void DrawVisualDebugging()
    {
        if (!visualDebuggingEnabled)
        {
            return;
        }

        if (showRay)
        {
            Handles.color = rayColor;
            if (doSphereTest)
            {
                Handles.DrawAAPolyLine(10.0f * probeSize * 0.5f, 2, rayCastStart, rayCastEnd);
            }
            else
            {
                Handles.DrawAAPolyLine(rayLineWidth, 2, rayCastStart, rayCastEnd);
            }

            if (showArmEndpoints)
            {
                Handles.color = armStartColor;
                Handles.SphereHandleCap(0, rayCastStart, Quaternion.identity, endpointSize, EventType.Repaint);

                Handles.color = armEndColor;
                Handles.SphereHandleCap(0, rayCastEnd, Quaternion.identity, endpointSize, EventType.Repaint);
            }
        }

        if (showCollisionPoint && doCollisionTest)
        {
            Handles.color = collisionPointColor;
            Handles.SphereHandleCap(0, targetCameraPosition, Quaternion.identity, collisionPointSize, EventType.Repaint);
        }
    }
#endif

    #endregion
}

```