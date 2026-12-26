<p align="center">
  <a href="https://github.com/sameersaify/portfolio">
    <img src="./assets/hero.svg" alt="Sameer Saifi — Full-Stack Developer Hero Section" width="100%" />
  </a>
</p>
Indentation repaired.
sameer@Mortal:~/TRUTHCHAIN-AI$ backend/.venv/bin/python -m py_compile backend/detection/image_detector.py
sameer@Mortal:~/TRUTHCHAIN-AI$ cd ~/TRUTHCHAIN-AI

sed -n '82,110p' backend/detection/image_detector.py
        raise RuntimeError(
            "Could not communicate with the Smaug inference service."
        ) from exc

    if not isinstance(result, dict) or result.get("success") is not True:
        raise RuntimeError("Smaug inference was unsuccessful.")

    try:
        raw_score = float(result["ai_probability"])
    except (KeyError, TypeError, ValueError) as exc:
        raise ValueError(
            "Smaug returned an invalid response."
        ) from exc

    if not math.isfinite(raw_score) or not 0 <= raw_score <= 1:
        raise ValueError(
            "Smaug returned an invalid AI probability."
        )

    return {
        "is_demo": False,
        "model": {
            "name": MODEL_NAME,
            "version": MODEL_VERSION,
            "preprocessing_version": PREPROCESSING_VERSION,
        },
        "raw_score": round(raw_score, 6),
        "calibrated": None,
        "calibration_version": "not_independently_calibrated",
sameer@Mortal:~/TRUTHCHAIN-AI$ c
