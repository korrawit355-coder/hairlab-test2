{
  "title": "HAIRLAB Reconstruction Test v0.1",
  "input": "face-scan.json",
  "views": [
    {
      "name": "front",
      "yawDeg": -0.6,
      "matrixYawDeg": -0.16806694601257724,
      "count": 478,
      "color": [
        255,
        105,
        97
      ]
    },
    {
      "name": "left30",
      "yawDeg": 34.2,
      "matrixYawDeg": 17.94336016394758,
      "count": 478,
      "color": [
        80,
        190,
        255
      ]
    },
    {
      "name": "left50",
      "yawDeg": 54.3,
      "matrixYawDeg": 25.142682618861414,
      "count": 478,
      "color": [
        255,
        190,
        70
      ]
    },
    {
      "name": "left65",
      "yawDeg": 67.5,
      "matrixYawDeg": 29.680783235890846,
      "count": 478,
      "color": [
        175,
        120,
        255
      ]
    },
    {
      "name": "right30",
      "yawDeg": -29.7,
      "matrixYawDeg": -15.993001747363532,
      "count": 478,
      "color": [
        80,
        220,
        160
      ]
    },
    {
      "name": "right50",
      "yawDeg": -50.3,
      "matrixYawDeg": -24.675713161871816,
      "count": 478,
      "color": [
        255,
        120,
        205
      ]
    },
    {
      "name": "right65",
      "yawDeg": -70.5,
      "matrixYawDeg": -32.72220294299374,
      "count": 478,
      "color": [
        190,
        210,
        90
      ]
    }
  ],
  "totalSparsePoints": 3346,
  "method": "Each view landmark is translated relative to MediaPipe landmark index 1 (nose tip), scaled using the experimental iris mmPerPx value, then inverse-rotated around Y using the stored approximate yawDeg. Z uses MediaPipe relative depth.",
  "limitations": [
    "Not metric reconstruction; scale is experimental and low confidence.",
    "Stored yawDeg is approximate and differs materially from poseFromMatrixDeg yaw.",
    "No camera intrinsics, calibrated camera poses, dense depth, multi-view stereo, surface fusion, or mesh.",
    "Head motion/expression and perspective changes are not solved.",
    "Colors are sampled landmark pixels, not a UV texture.",
    "Do not use this cloud for manufacturing, fit, medical, or measurement purposes."
  ],
  "poseYawComparison": [
    {
      "view": "front",
      "storedYawDeg": -0.6,
      "matrixYawDeg": -0.16806694601257724
    },
    {
      "view": "left30",
      "storedYawDeg": 34.2,
      "matrixYawDeg": 17.94336016394758
    },
    {
      "view": "left50",
      "storedYawDeg": 54.3,
      "matrixYawDeg": 25.142682618861414
    },
    {
      "view": "left65",
      "storedYawDeg": 67.5,
      "matrixYawDeg": 29.680783235890846
    },
    {
      "view": "right30",
      "storedYawDeg": -29.7,
      "matrixYawDeg": -15.993001747363532
    },
    {
      "view": "right50",
      "storedYawDeg": -50.3,
      "matrixYawDeg": -24.675713161871816
    },
    {
      "view": "right65",
      "storedYawDeg": -70.5,
      "matrixYawDeg": -32.72220294299374
    }
  ]
}