
```Python

def fourier_features(
    lat: float, lon: float, time_of_year: float, time_of_day: float, num_harmonics: int = 5
) -> np.ndarray:
    """
    Calculate the fourier features for a given lat/lon and time of year and time of day
    Args:
        lat: Latitude of the location
        lon: Longitude of the location
        time_of_year: Time of year, in fraction of the days in year
        time_of_day: Time of day, in fraction of the day since the start of the day
        num_harmonics: Number of harmonics to use

    Returns:
        Array of fourier features
    """
    # Calculate the fourier features
    features = []
    for i in range(1, num_harmonics + 1):
        features.append(np.sin(i * 2 * np.pi * time_of_year))
        features.append(np.cos(i * 2 * np.pi * time_of_year))
        features.append(np.sin(i * 2 * np.pi * time_of_day))
        features.append(np.cos(i * 2 * np.pi * time_of_day))
    # Add the lat/lon sin and cos
    features.append(np.sin(lat))
    features.append(np.cos(lat))
    features.append(np.sin(lon))
    features.append(np.cos(lon))
    return np.array(features)

```