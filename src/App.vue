<script setup>
import { ref, watch, computed } from 'vue'
 
const searchText = ref('')
const searchResults = ref([])
const selectedCity = ref(JSON.parse(localStorage.getItem('weather_last_opened_city') || 'null'))
const lastSearchedCity = ref(JSON.parse(localStorage.getItem('weather_last_searched_city') || 'null'))
const savedCities = ref(JSON.parse(localStorage.getItem('weather_saved_cities') || '[]'))

// Fallback-Migration von altem Key, falls vorhanden
const storedLocation =
  localStorage.getItem('weather_gps_location') ||
  localStorage.getItem('weather_standard_city')
const currentLocation = ref(storedLocation ? JSON.parse(storedLocation) : null)

// Wetter-Cache für alle Städte: { [cityKey]: { data, updatedAt } }
const weatherCache = ref(JSON.parse(localStorage.getItem('weather_data_cache') || '{}'))

// Menü- & UI-Zustände
const isMenuOpen = ref(false)
const isMenuClosing = ref(false)
const isEditingSaved = ref(false)
const isRefreshingWeather = ref(false)

const justRefreshed = ref(false)
let refreshAnimTimer = null

const triggerRefreshAnimation = () => {
  clearTimeout(refreshAnimTimer)
  justRefreshed.value = true
  refreshAnimTimer = setTimeout(() => {
    justRefreshed.value = false
  }, 450)
}

// Session-Merker, ob GPS in diesem Seitenaufruf schon erfolgreich/beantwortet wurde
const hasResolvedGpsThisSession = ref(false)
const geoPermissionState = ref(localStorage.getItem('weather_loc_permission') || 'prompt')
const supportsGeolocationElement = typeof window !== 'undefined' && 'HTMLGeolocationElement' in window

// Dezentes Popup-Badge (Toast) statt alert()
const statusToast = ref(null)
let toastTimer = null

const showToast = (message, type = 'info', duration = 4000, showGeoRecovery = false) => {
  clearTimeout(toastTimer)
  statusToast.value = { message, type, showGeoRecovery }
  toastTimer = setTimeout(() => {
    statusToast.value = null
  }, duration)
}

const dismissToast = () => {
  clearTimeout(toastTimer)
  statusToast.value = null
}

// --- THEME-VERWALTUNG (System / Hell / Dunkel) ---
const themeMode = ref(localStorage.getItem('weather_theme_mode') || 'system')
const systemPrefersDark = ref(
  typeof window !== 'undefined' && window.matchMedia('(prefers-color-scheme: dark)').matches
)

const themeTitles = {
  system: 'Design: Automatisch (System)',
  light: 'Design: Hell',
  dark: 'Design: Dunkel'
}

// Berechnet reaktiv den aktiven Zustand
const isDarkMode = computed(() => {
  if (themeMode.value === 'dark') return true
  if (themeMode.value === 'light') return false
  return systemPrefersDark.value
})

const applyTheme = () => {
  if (typeof document !== 'undefined') {
    const isDark = isDarkMode.value
    document.documentElement.classList.toggle('dark', isDark)
    document.documentElement.style.colorScheme = isDark ? 'dark' : 'light'
  }
}

// Durchklicken: System -> Hell -> Dunkel -> System ...
const cycleTheme = () => {
  if (themeMode.value === 'system') {
    themeMode.value = 'light'
  } else if (themeMode.value === 'light') {
    themeMode.value = 'dark'
  } else {
    themeMode.value = 'system'
  }
  localStorage.setItem('weather_theme_mode', themeMode.value)
  applyTheme()
}

// Systemwechsel live mitverfolgen
if (typeof window !== 'undefined') {
  const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)')
  mediaQuery.addEventListener('change', (e) => {
    systemPrefersDark.value = e.matches
    applyTheme()
  })
  applyTheme()
}

// Hilfsfunktionen für Stadt-Vergleich & Cache-Schlüssel
const getCityKey = (city) => {
  if (!city) return ''
  return `${Number(city.lan).toFixed(3)}_${Number(city.lon).toFixed(3)}`
}

const isSamePlace = (a, b) =>
  Boolean(a && b && Math.abs(a.lan - b.lan) < 0.01 && Math.abs(a.lon - b.lon) < 0.01)

const isCitySaved = (city) => {
  if (!city) return false
  return savedCities.value.some(c => isSamePlace(c, city))
}

const cityTitleSizeClass = computed(() => {
  const len = (selectedCity.value?.name || '').trim().length
  if (len >= 24) return 'title-xs'
  if (len >= 16) return 'title-sm'
  return ''
})

// Aktuelles Wetter & Aktualisierungszeit direkt aus dem Cache ableiten
const weather = computed(() => {
  const key = getCityKey(selectedCity.value)
  return key ? weatherCache.value[key]?.data || null : null
})

const lastUpdatedTimestamp = computed(() => {
  const key = getCityKey(selectedCity.value)
  return key ? weatherCache.value[key]?.updatedAt || null : null
})

const formattedLastUpdated = computed(() => {
  if (!lastUpdatedTimestamp.value) return ''
  const date = new Date(lastUpdatedTimestamp.value)
  const now = new Date()

  const isSameDay =
    date.getFullYear() === now.getFullYear() &&
    date.getMonth() === now.getMonth() &&
    date.getDate() === now.getDate()

  const timeStr = date.toLocaleTimeString('de-DE', {
    hour: '2-digit',
    minute: '2-digit'
  })

  if (isSameDay) {
    return `${timeStr} Uhr`
  }

  const weekday = date.toLocaleDateString('de-DE', { weekday: 'short' }).replace('.', '')
  const dateStr = date.toLocaleDateString('de-DE', { day: '2-digit', month: '2-digit' })
  return `${weekday}, ${dateStr} · ${timeStr} Uhr`
})

// Cache speichern & alte Einträge nicht mehr benötigter Städte bereinigen
const persistWeatherCache = () => {
  const activeKeys = new Set(
    [
      selectedCity.value,
      currentLocation.value,
      lastSearchedCity.value,
      ...savedCities.value
    ]
      .filter(Boolean)
      .map(getCityKey)
  )

  const pruned = {}
  Object.keys(weatherCache.value).forEach((key) => {
    if (activeKeys.has(key)) {
      pruned[key] = weatherCache.value[key]
    }
  })
  weatherCache.value = pruned

  try {
    localStorage.setItem('weather_data_cache', JSON.stringify(pruned))
  } catch (e) {
    console.warn('Wetter-Cache konnte nicht gespeichert werden:', e)
  }
}

// Wetterdaten für eine oder mehrere Städte gleichzeitig laden (Open-Meteo Multi-Location)
const buildWeatherUrl = (lats, lons) =>
  `https://api.open-meteo.com/v1/forecast?latitude=${lats}&longitude=${lons}&hourly=temperature_2m,precipitation_probability,precipitation,weather_code,is_day,cloud_cover&daily=sunrise,sunset,temperature_2m_max,temperature_2m_min,weather_code,precipitation_sum&forecast_days=9&timezone=auto&current=apparent_temperature`

const fetchWeatherForCities = async (cities) => {
  const uniqueMap = new Map()
  cities.filter(Boolean).forEach((c) => {
    const key = getCityKey(c)
    if (key && !uniqueMap.has(key)) uniqueMap.set(key, c)
  })

  const uniqueCities = Array.from(uniqueMap.values())
  if (uniqueCities.length === 0) return false

  const lats = uniqueCities.map(c => c.lan).join(',')
  const lons = uniqueCities.map(c => c.lon).join(',')

  try {
    const res = await fetch(buildWeatherUrl(lats, lons))
    if (!res.ok) throw new Error(`HTTP ${res.status}`)

    const json = await res.json()
    const results = Array.isArray(json) ? json : [json]
    const now = Date.now()
    const nextCache = { ...weatherCache.value }

    uniqueCities.forEach((city, idx) => {
      if (results[idx] && results[idx].hourly) {
        nextCache[getCityKey(city)] = {
          data: results[idx],
          updatedAt: now
        }
      }
    })

    weatherCache.value = nextCache
    persistWeatherCache()
    return true
  } catch {
    // Fallback: Einzeln laden, falls bei einer Koordinate etwas hakt
    const settled = await Promise.allSettled(
      uniqueCities.map(async (city) => {
        const res = await fetch(buildWeatherUrl(city.lan, city.lon))
        if (!res.ok) throw new Error()
        const data = await res.json()
        return { city, data }
      })
    )

    let anySuccess = false
    const now = Date.now()
    const nextCache = { ...weatherCache.value }

    settled.forEach((item) => {
      if (item.status === 'fulfilled' && item.value.data?.hourly) {
        nextCache[getCityKey(item.value.city)] = {
          data: item.value.data,
          updatedAt: now
        }
        anySuccess = true
      }
    })

    if (anySuccess) {
      weatherCache.value = nextCache
      persistWeatherCache()
    }
    return anySuccess
  }
}

// Alle Städte manuell aktualisieren (ohne GPS-Abfrage!)
const refreshAllCitiesWeather = async () => {
  if (isRefreshingWeather.value) return
  isRefreshingWeather.value = true

  const allCities = [
    selectedCity.value,
    currentLocation.value,
    lastSearchedCity.value,
    ...savedCities.value
  ]

  const ok = await fetchWeatherForCities(allCities)
  isRefreshingWeather.value = false

  if (ok) {
    triggerRefreshAnimation()
    showToast('Wetterdaten aller Städte aktualisiert.', 'info', 2500)
  } else {
    showToast('Wetterdaten konnten nicht aktualisiert werden.', 'warning', 4000)
  }
}

// Menü kontrolliert schließen
const closeMenu = () => {
  isMenuClosing.value = true
  setTimeout(() => {
    isMenuOpen.value = false
    isMenuClosing.value = false
    isEditingSaved.value = false
  }, 200)
}

// Aktive Stadt setzen & merken
const setActiveCity = (cityObj) => {
  selectedCity.value = cityObj
  localStorage.setItem('weather_last_opened_city', JSON.stringify(cityObj))
}

// Stadt in die gespeicherte Liste aufnehmen (mit Land & Region)
const addCityToSaved = (city, event) => {
  if (event) event.stopPropagation()
  if (!city) return

  if (!isCitySaved(city)) {
    savedCities.value.unshift({
      name: city.name,
      lan: city.lan,
      lon: city.lon,
      country: city.country || '',
      admin1: city.admin1 || ''
    })
    if (savedCities.value.length > 20) savedCities.value.pop()
    localStorage.setItem('weather_saved_cities', JSON.stringify(savedCities.value))
    showToast(`„${city.name}“ gespeichert.`, 'info', 2500)
  }
}

// Gespeicherte Stadt im Bearbeiten-Modus löschen
const removeSavedCity = (index, event) => {
  event.stopPropagation()
  const removed = savedCities.value[index]
  savedCities.value.splice(index, 1)
  localStorage.setItem('weather_saved_cities', JSON.stringify(savedCities.value))

  if (savedCities.value.length === 0) {
    isEditingSaved.value = false
  }

  // Falls gelöschte Stadt aktiv war -> zurück zur Standortstadt
  if (
    selectedCity.value &&
    !selectedCity.value.isCurrentLocation &&
    isSamePlace(selectedCity.value, removed)
  ) {
    if (currentLocation.value) {
      setActiveCity({ ...currentLocation.value, isCurrentLocation: true })
    }
  }
  persistWeatherCache()
}

// Gesuchte Stadt im oberen Menü-Slot erneut auswählen
const selectLastSearchedCity = () => {
  if (!lastSearchedCity.value) return
  setActiveCity({ ...lastSearchedCity.value, isCurrentLocation: false })
  closeMenu()
}

// Aus gespeicherten Städten auswählen
const selectSavedCity = (city) => {
  if (isEditingSaved.value) return
  setActiveCity({
    name: city.name,
    lan: city.lan,
    lon: city.lon,
    country: city.country || '',
    admin1: city.admin1 || '',
    isCurrentLocation: false
  })
  closeMenu()
}

// Suchergebnis anklicken -> Land und Bundesland/Region mitspeichern
const selectSearchCity = (city) => {
  const chosenCity = {
    name: city.name,
    lan: city.latitude,
    lon: city.longitude,
    country: city.country || '',
    admin1: city.admin1 || ''
  }

  lastSearchedCity.value = chosenCity
  localStorage.setItem('weather_last_searched_city', JSON.stringify(chosenCity))

  setActiveCity({ ...chosenCity, isCurrentLocation: false })

  searchText.value = ''
  searchResults.value = []
  closeMenu()
}

// Browser-Berechtigungsstatus sauber ermitteln
const getGeoPermissionState = async () => {
  if (navigator.permissions?.query) {
    try {
      const status = await navigator.permissions.query({ name: 'geolocation' })
      geoPermissionState.value = status.state
      localStorage.setItem('weather_loc_permission', status.state)
      return status.state // 'granted' | 'prompt' | 'denied'
    } catch {
      // Fallback
    }
  }
  const fallbackState = localStorage.getItem('weather_loc_permission') || 'prompt'
  geoPermissionState.value = fallbackState
  return fallbackState
}

// Ermittelt die Landeshauptstadt als sicheres Backup ohne IP-API
const getFallbackCapitalCity = () => {
  let timeZone = ''
  try {
    timeZone = Intl.DateTimeFormat().resolvedOptions().timeZone || ''
  } catch { }

  let lang = ''
  try {
    lang = (navigator.language || '').toLowerCase()
  } catch { }

  // Automatische Zuordnung nach Zeitzone / Sprache
  if (timeZone === 'Europe/Vienna' || lang.endsWith('-at')) {
    return { name: 'Wien', country: 'Österreich', admin1: 'Wien', lan: 48.20849, lon: 16.37208, isRealGps: false }
  }
  if (timeZone === 'Europe/Zurich' || lang.endsWith('-ch')) {
    return { name: 'Bern', country: 'Schweiz', admin1: 'Kanton Bern', lan: 46.94809, lon: 7.44744, isRealGps: false }
  }
  if (timeZone === 'Europe/Paris' || lang.startsWith('fr')) {
    return { name: 'Paris', country: 'Frankreich', admin1: 'Île-de-France', lan: 48.85341, lon: 2.3488, isRealGps: false }
  }
  if (timeZone === 'Europe/Rome' || lang.startsWith('it')) {
    return { name: 'Rom', country: 'Italien', admin1: 'Latium', lan: 41.89193, lon: 12.51133, isRealGps: false }
  }
  if (timeZone === 'Europe/Madrid' || lang.startsWith('es')) {
    return { name: 'Madrid', country: 'Spanien', admin1: 'Madrid', lan: 40.4165, lon: -3.70256, isRealGps: false }
  }
  if (timeZone === 'Europe/Amsterdam' || lang.endsWith('-nl')) {
    return { name: 'Amsterdam', country: 'Niederlande', admin1: 'Nordholland', lan: 52.37403, lon: 4.88969, isRealGps: false }
  }
  if (timeZone === 'Europe/Brussels' || lang.endsWith('-be')) {
    return { name: 'Brüssel', country: 'Belgien', admin1: 'Region Brüssel-Hauptstadt', lan: 50.85045, lon: 4.34878, isRealGps: false }
  }
  if (timeZone === 'Europe/London' || lang === 'en-gb') {
    return { name: 'London', country: 'Vereinigtes Königreich', admin1: 'England', lan: 51.50853, lon: -0.12574, isRealGps: false }
  }

  // Standard: Deutschland (Berlin)
  return { name: 'Berlin', country: 'Deutschland', admin1: 'Berlin', lan: 52.52437, lon: 13.41053, isRealGps: false }
}

// Fallback beim ersten Start (Landeshauptstadt statt fehlerhafter IP-API)
const loadFallbackCity = () => {
  if (currentLocation.value) {
    setActiveCity({ ...currentLocation.value, isCurrentLocation: true })
    return
  }

  if (savedCities.value.length > 0) {
    setActiveCity({ ...savedCities.value[0], isCurrentLocation: false })
    return
  }

  const fallback = getFallbackCapitalCity()
  currentLocation.value = fallback
  localStorage.setItem('weather_gps_location', JSON.stringify(fallback))
  setActiveCity({ ...fallback, isCurrentLocation: true })
}

// Gemeinsame Verarbeitung erfolgreicher GPS-Koordinaten (jetzt mit Land & Bundesland)
const applyGpsCoordinates = async (latitude, longitude, switchToIt = false) => {
  hasResolvedGpsThisSession.value = true
  geoPermissionState.value = 'granted'
  localStorage.setItem('weather_loc_permission', 'granted')

  let locationName = 'Mein Standort'
  let country = ''
  let admin1 = ''

  try {
    const response = await fetch(
      `https://nominatim.openstreetmap.org/reverse?lat=${latitude}&lon=${longitude}&format=jsonv2&zoom=10&addressdetails=1&accept-language=de`
    )
    if (response.ok) {
      const data = await response.json()
      const address = data.address || {}
      locationName =
        address.city || address.town || address.village || address.municipality || 'Mein Standort'
      country = address.country || ''
      admin1 = address.state || address.county || ''
    }
  } catch (e) {
    console.error('Reverse Geocoding Fehler:', e)
  }

  const gpsCity = {
    name: locationName,
    lan: latitude,
    lon: longitude,
    country,
    admin1,
    isRealGps: true
  }

  currentLocation.value = gpsCity
  localStorage.setItem('weather_gps_location', JSON.stringify(gpsCity))

  if (switchToIt || !selectedCity.value || selectedCity.value.isCurrentLocation) {
    setActiveCity({ ...gpsCity, isCurrentLocation: true })
  }
}

// Handler für das native <geolocation>-Element (Chrome/Edge 144+ Recovery)
const handleGeolocationElement = async (event) => {
  const el = event.target
  if (el?.position) {
    dismissToast()
    closeMenu()
    await applyGpsCoordinates(el.position.coords.latitude, el.position.coords.longitude, true)
  } else if (el?.error) {
    if (el.error.code === el.error.PERMISSION_DENIED) {
      geoPermissionState.value = 'denied'
      localStorage.setItem('weather_loc_permission', 'denied')
    } else {
      showToast('Standort konnte gerade nicht ermittelt werden.', 'warning', 4000)
    }
  }
}

const showLocationBlockedToast = () => {
  showToast(
    supportsGeolocationElement
      ? 'Standort blockiert'
      : 'Standort blockiert (in Browser-Einstellungen erlauben)',
    'warning',
    supportsGeolocationElement ? 9000 : 5000,
    supportsGeolocationElement
  )
}

// Klassische GPS-Standortabfrage
const requestGpsLocation = ({ showFeedback = false, switchToIt = false } = {}) => {
  if (!navigator.geolocation) {
    if (showFeedback) {
      showToast('Dieser Browser unterstützt keine Standortbestimmung.', 'warning')
    }
    return
  }

  let locationResolved = false
  const safetyTimer = setTimeout(() => {
    if (!locationResolved && showFeedback) {
      showToast('Standortabfrage dauert zu lange – zeige letzten bekannten Ort.', 'warning')
    }
  }, 9000)

  navigator.geolocation.getCurrentPosition(
    async (position) => {
      locationResolved = true
      clearTimeout(safetyTimer)
      await applyGpsCoordinates(position.coords.latitude, position.coords.longitude, switchToIt)
    },
    (error) => {
      locationResolved = true
      clearTimeout(safetyTimer)

      if (error.code === error.PERMISSION_DENIED) {
        geoPermissionState.value = 'denied'
        localStorage.setItem('weather_loc_permission', 'denied')
        if (showFeedback) {
          showLocationBlockedToast()
        }
      } else if (showFeedback) {
        showToast(
          'Standort konnte gerade nicht ermittelt werden – zeige letzten bekannten Ort.',
          'warning',
          4500
        )
      }
    },
    { enableHighAccuracy: true, timeout: 8000, maximumAge: 0 }
  )
}

// Klick auf die Standortstadt im Menü
const selectLocationCity = async () => {
  if (currentLocation.value) {
    setActiveCity({ ...currentLocation.value, isCurrentLocation: true })
  }
  closeMenu()

  const permState = await getGeoPermissionState()

  if (permState === 'granted' && currentLocation.value?.isRealGps) {
    return
  }

  if (permState === 'prompt' && hasResolvedGpsThisSession.value && currentLocation.value?.isRealGps) {
    return
  }

  requestGpsLocation({ showFeedback: true, switchToIt: true })
}



// Suche mit Debounce + Abbruch alter Requests
let searchTimer = null
let searchController = null

const clearSearch = () => {
  clearTimeout(searchTimer)
  searchController?.abort()
  searchText.value = ''
  searchResults.value = []
}

const onSearchInput = (event) => {
  searchText.value = event.target.value
  searchCity()
}

const searchCity = () => {
  clearTimeout(searchTimer)
  const query = searchText.value.trim()

  if (query.length < 2) {
    searchResults.value = []
    return
  }

  searchTimer = setTimeout(async () => {
    searchController?.abort()
    searchController = new AbortController()

    try {
      const response = await fetch(
        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(query)}&count=8&language=de&format=json`,
        { signal: searchController.signal }
      )
      const data = await response.json()
      searchResults.value = data.results || []
    } catch (e) {
      if (e.name !== 'AbortError') console.error(e)
    }
  }, 300)
}

const weatherDescriptions = {
  // Klar / Wolken
  0: "Klarer Himmel",
  1: "Überwiegend klar",
  2: "Teilweise bewölkt",
  3: "Bedeckter Himmel",

  // Nebel
  45: "Nebel",
  48: "Nebel mit Reifablagerung",

  // Nieselregen
  51: "Leichter Nieselregen",
  53: "Mäßiger Nieselregen",
  55: "Starker Nieselregen",

  // Gefrierender Nieselregen
  56: "Leichter gefrierender Nieselregen",
  57: "Starker gefrierender Nieselregen",

  // Regen
  61: "Leichter Regen",
  63: "Mäßiger Regen",
  65: "Starker Regen",

  // Gefrierender Regen
  66: "Leichter gefrierender Regen",
  67: "Starker gefrierender Regen",

  // Schnee
  71: "Leichter Schneefall",
  73: "Mäßiger Schneefall",
  75: "Starker Schneefall",
  77: "Schneegriesel",

  // Regenschauer
  80: "Leichte Regenschauer",
  81: "Mäßige Regenschauer",
  82: "Starke Regenschauer",

  // Schneeschauer
  85: "Leichte Schneeschauer",
  86: "Starke Schneeschauer",

  // Gewitter
  95: "Gewitter",
  96: "Gewitter mit leichtem Hagel",
  97: "Starkes Gewitter",
  99: "Gewitter mit starkem Hagel"
};


watch(
  selectedCity,
  async (value) => {
    if (!value) return
    const key = getCityKey(value)
    const cached = weatherCache.value[key]
    const isStale = !cached || Date.now() - cached.updatedAt > 10 * 60 * 1000

    if (isStale) {
      const hadCached = Boolean(cached?.data)
      const ok = await fetchWeatherForCities([value])
      if (hadCached && ok && getCityKey(selectedCity.value) === key) {
        triggerRefreshAnimation()
      }
    }
  },
  { immediate: true }
)

// Start / Reload Logik
const initApp = async () => {
  const permState = await getGeoPermissionState()
  const isFirstOpen = !selectedCity.value

  if (isFirstOpen) {
    await loadFallbackCity()
  }

  // Standort beim Start/Reload abfragen (oder Recovery-Toast zeigen),
  // wenn zuletzt die Standortstadt aktiv war (oder beim allerersten Öffnen)
  if (selectedCity.value?.isCurrentLocation) {
    if (permState === 'denied' && navigator.permissions?.query) {
      showLocationBlockedToast()
    } else {
      requestGpsLocation({
        showFeedback: true,
        switchToIt: true
      })
    }
  }
}

initApp()

const getLocalTimeForTimezone = (timeZone) => {
  const now = new Date();

  return new Intl.DateTimeFormat('sv-SE', {
    timeZone,
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    hour12: false
  })
    .format(now)
    .replace(' ', 'T');
};

const meteoconIcons = {
  // Klar / Wolken (Standard WMO 0, 1, 2, 3)
  0: { day: 'clear-day', night: 'clear-night' },
  1: { day: 'mostly-clear-day', night: 'mostly-clear-night' },
  2: { day: 'partly-cloudy-day', night: 'partly-cloudy-night' },
  3: { day: 'overcast-day', night: 'overcast-night' },

  // Nebel (WMO 45, 48) - Fallback, wird unten dynamisch über cloud_cover verfeinert
  45: { day: 'fog-day', night: 'fog-night' },
  48: { day: 'fog-day', night: 'fog-night' },

  // Nieselregen / Leichter Regen (WMO 51-57, 61, 80) -> Stufe 1 (Drizzle)
  51: { day: 'mostly-clear-day-drizzle', night: 'mostly-clear-night-drizzle' },
  53: { day: 'mostly-clear-day-drizzle', night: 'mostly-clear-night-drizzle' },
  55: { day: 'mostly-clear-day-drizzle', night: 'mostly-clear-night-drizzle' },
  56: { day: 'mostly-clear-day-drizzle', night: 'mostly-clear-night-drizzle' },
  57: { day: 'mostly-clear-day-drizzle', night: 'mostly-clear-night-drizzle' },
  61: { day: 'mostly-clear-day-rain', night: 'mostly-clear-night-rain' },
  80: { day: 'mostly-clear-day-rain', night: 'mostly-clear-night-rain' },

  // Mäßiger Regen (WMO 63, 66, 81) -> Stufe 3 (Partly Cloudy Rain)
  63: { day: 'partly-cloudy-day-rain', night: 'partly-cloudy-night-rain' },
  66: { day: 'partly-cloudy-day-rain', night: 'partly-cloudy-night-rain' },
  81: { day: 'partly-cloudy-day-rain', night: 'partly-cloudy-night-rain' },

  // Starker Regen (WMO 65, 67, 82) -> Stufe 4 (Overcast Rain)
  65: { day: 'overcast-day-rain', night: 'overcast-night-rain' },
  67: { day: 'overcast-day-rain', night: 'overcast-night-rain' },
  82: { day: 'overcast-day-rain', night: 'overcast-night-rain' },

  // Schnee (aufsteigend nach Bewölkung)
  71: { day: 'mostly-clear-day-snow', night: 'mostly-clear-night-snow' },
  73: { day: 'partly-cloudy-day-snow', night: 'partly-cloudy-night-snow' },
  75: { day: 'overcast-day-snow', night: 'overcast-night-snow' },
  77: { day: 'overcast-day-snow', night: 'overcast-night-snow' },
  85: { day: 'partly-cloudy-day-snow', night: 'partly-cloudy-night-snow' },
  86: { day: 'extreme-day-snow', night: 'extreme-night-snow' },

  // Gewitter OHNE Niederschlag (WMO 95, 97 - rein nach Bewölkungsstufe)
  95: { day: 'thunderstorms-day', night: 'thunderstorms-night' },
  97: { day: 'thunderstorms-extreme-day', night: 'thunderstorms-extreme-night' },

  // Gewitter MIT leichtem Hagel/Regen (WMO 96, 99)
  96: { day: 'thunderstorms-day-hail', night: 'thunderstorms-night-hail' },
  99: { day: 'extreme-thunderstorms-day-hail', night: 'extreme-thunderstorms-night-hail' }
};

const getWeatherIcon = (wmoCode, isDay, precipitation = 0, cloudCover = 50) => {
  let iconName = '';

  // 1. NEBEL-BEHANDLUNG (WMO 45, 48) anhand der echten Wolkenmenge (cloud_cover in %)
  if ([45, 48].includes(wmoCode)) {
    if (cloudCover < 20) {
      iconName = isDay === 1 ? 'mostly-clear-day-fog' : 'mostly-clear-night-fog';
    } else if (cloudCover < 70) {
      iconName = isDay === 1 ? 'partly-cloudy-day-fog' : 'partly-cloudy-night-fog';
    } else {
      iconName = isDay === 1 ? 'overcast-day-fog' : 'overcast-night-fog';
    }
  }
  // 2. GEWITTER-BEHANDLUNG (WMO 95, 96, 97, 99)
  else if ([95, 96, 97, 99].includes(wmoCode)) {
    const hasRain = precipitation > 0;

    if (hasRain) {
      if (precipitation < 1.0) {
        iconName = isDay === 1 ? 'thunderstorms-mostly-clear-day-drizzle' : 'thunderstorms-mostly-clear-night-drizzle';
      } else if (precipitation < 3.0) {
        iconName = isDay === 1 ? 'thunderstorms-day-rain' : 'thunderstorms-night-rain';
      } else {
        iconName = isDay === 1 ? 'thunderstorms-overcast-day-rain' : 'thunderstorms-overcast-night-rain';
      }
    } else {
      if (cloudCover < 30) {
        iconName = isDay === 1 ? 'thunderstorms-mostly-clear-day' : 'thunderstorms-mostly-clear-night';
      } else if (cloudCover < 70) {
        iconName = isDay === 1 ? 'thunderstorms-day' : 'thunderstorms-night';
      } else {
        iconName = isDay === 1 ? 'thunderstorms-overcast-day' : 'thunderstorms-overcast-night';
      }
    }
  }
  // 3. STANDARD- ODER REGEN-/SCHNEE-BEHANDLUNG
  else {
    const icon = meteoconIcons[wmoCode];
    if (!icon) {
      iconName = isDay === 1 ? 'mostly-clear-day' : 'mostly-clear-night';
    } else {
      iconName = isDay === 1 ? icon.day : icon.night;
    }
  }

  // Direkt die CDN-URL zurückgeben ohne new URL()
  return `https://cdn.jsdelivr.net/npm/@meteocons/svg/fill/${iconName}.svg`;
};


const weatherPriority = {
  // Gewitter
  99: 120,
  97: 115,
  96: 110,
  95: 105,

  // Starker Regen / Schauer
  82: 90,
  67: 85,
  65: 80,

  // Starker Schnee
  86: 80,
  75: 75,

  // Mäßiger Regen
  81: 65,
  66: 65,
  63: 60,

  // Schneeschauer
  85: 55,

  // Leichter Regen
  80: 45,
  61: 40,

  // Schnee
  73: 40,
  71: 35,
  77: 35,

  // Nieselregen
  57: 30,
  56: 28,
  55: 25,
  53: 22,
  51: 20,

  // Nebel
  48: 18,
  45: 15,

  // Bewölkung
  3: 12,
  2: 10,
  1: 8,
  0: 5
};



const weatherGroups = {
  thunderstorm: [95, 96, 97, 99],

  heavyRain: [65, 67, 82],

  heavySnow: [75, 86],

  rain: [61, 63, 66, 80, 81],

  snow: [71, 73, 77, 85],

  drizzle: [51, 53, 55, 56, 57],

  fog: [45, 48],

  clouds: [0, 1, 2, 3]
};


const getHoursForCodes = (counts, codes) => {
  return codes.reduce(
    (total, code) => total + (counts[code] || 0),
    0
  );
};


const getIconForPeriod = (indices, isDay) => {
  if (!indices?.length || !weather.value?.hourly) {
    return null;
  }

  const hourly = weather.value.hourly;

  const weatherPeriods = indices
    .map(index => ({
      code: hourly.weather_code[index],
      precipitation: hourly.precipitation[index] ?? 0
    }))
    .filter(
      weather => weather.code !== undefined &&
        weather.code !== null
    );

  if (!weatherPeriods.length) {
    return null;
  }

  const codes = weatherPeriods.map(weather => weather.code);

  const totalHours = codes.length;


  const counts = {};

  codes.forEach(code => {
    counts[code] = (counts[code] || 0) + 1;
  });

  const thunderstormHours = getHoursForCodes(
    counts,
    weatherGroups.thunderstorm
  );

  if (thunderstormHours > 0) {

    const thunderstormWeather = weatherPeriods
      .filter(weather =>
        weatherGroups.thunderstorm.includes(weather.code)
      )
      .sort((a, b) => {

        if (a.precipitation > 0 && b.precipitation <= 0) {
          return -1;
        }

        if (a.precipitation <= 0 && b.precipitation > 0) {
          return 1;
        }

        return (
          (weatherPriority[b.code] || 0) -
          (weatherPriority[a.code] || 0)
        );
      })[0];

    return getWeatherIcon(
      thunderstormWeather.code,
      isDay,
      thunderstormWeather.precipitation
    );
  }


  const heavyRainHours = getHoursForCodes(
    counts,
    weatherGroups.heavyRain
  );

  if (
    heavyRainHours >= 2 &&
    heavyRainHours / totalHours >= 0.25
  ) {

    const code = weatherGroups.heavyRain
      .filter(code => counts[code])
      .sort((a, b) => {
        return (
          (weatherPriority[b] || 0) -
          (weatherPriority[a] || 0)
        );
      })[0];

    return getWeatherIcon(code, isDay);
  }

  const heavySnowHours = getHoursForCodes(
    counts,
    weatherGroups.heavySnow
  );

  if (
    heavySnowHours >= 2 &&
    heavySnowHours / totalHours >= 0.25
  ) {

    const code = weatherGroups.heavySnow
      .filter(code => counts[code])
      .sort((a, b) => {
        return (
          (weatherPriority[b] || 0) -
          (weatherPriority[a] || 0)
        );
      })[0];

    return getWeatherIcon(code, isDay);
  }


  const fogHours = getHoursForCodes(
    counts,
    weatherGroups.fog
  );

  const fogPercentage = fogHours / totalHours;

  if (fogPercentage >= 0.5) {

    const fogCode = weatherGroups.fog
      .filter(code => counts[code])
      .sort((a, b) => {
        return (
          (weatherPriority[b] || 0) -
          (weatherPriority[a] || 0)
        );
      })[0];

    return getWeatherIcon(
      fogCode,
      isDay
    );
  }


  const rainHours = getHoursForCodes(
    counts,
    weatherGroups.rain
  );

  const drizzleHours = getHoursForCodes(
    counts,
    weatherGroups.drizzle
  );

  if (
    rainHours >= 3 &&
    rainHours / totalHours >= 0.30
  ) {

    const rainCodes = weatherGroups.rain
      .filter(code => counts[code]);

    const code = rainCodes.sort((a, b) => {
      return (
        (weatherPriority[b] || 0) -
        (weatherPriority[a] || 0)
      );
    })[0];

    return getWeatherIcon(
      code,
      isDay
    );
  }


  if (rainHours < 3) {
    weatherGroups.rain.forEach(code => {
      delete counts[code];
    });

    weatherGroups.drizzle.forEach(code => {
      delete counts[code];
    });
  }


  const snowHours = getHoursForCodes(
    counts,
    weatherGroups.snow
  );

  if (
    snowHours >= 3 &&
    snowHours / totalHours >= 0.30
  ) {

    const snowCode = weatherGroups.snow
      .filter(code => counts[code])
      .sort((a, b) => {
        return (
          (weatherPriority[b] || 0) -
          (weatherPriority[a] || 0)
        );
      })[0];

    return getWeatherIcon(
      snowCode,
      isDay
    );
  }



  const scores = {};

  Object.entries(counts).forEach(([codeString, count]) => {

    const code = Number(codeString);

    const priority = weatherPriority[code] || 0;

    const percentage = count / totalHours;


    let score = count * priority;


    if (percentage < 0.15) {
      score *= 0.5;
    }

    if (percentage < 0.10) {
      score *= 0.5;
    }

    scores[code] = score;
  });



  const sortedCodes = Object.entries(scores)
    .sort((a, b) => {

      const scoreA = a[1];
      const scoreB = b[1];

      if (scoreA !== scoreB) {
        return scoreB - scoreA;
      }

      const priorityA =
        weatherPriority[Number(a[0])] || 0;

      const priorityB =
        weatherPriority[Number(b[0])] || 0;

      return priorityB - priorityA;
    });


  if (!sortedCodes.length) {
    return getWeatherIcon(
      codes[0],
      isDay
    );
  }


  const selectedCode = Number(
    sortedCodes[0][0]
  );

  return getWeatherIcon(
    selectedCode,
    isDay
  );
};



const thermoIconUrl = new URL('/node_modules/@meteocons/svg/fill/thermometer.svg', import.meta.url).href;
const sunriseIconUrl = new URL('/node_modules/@meteocons/svg/fill/sunrise.svg', import.meta.url).href;
const sunsetIconUrl = new URL('/node_modules/@meteocons/svg/fill/sunset.svg', import.meta.url).href;


const hourlyData = computed(() => {
  if (!weather.value) return [];

  const currentLocalTime = getLocalTimeForTimezone(
    weather.value.timezone
  );

  const currentHourStr = currentLocalTime.slice(0, 13) + ':00';

  const startIndex = Math.max(
    0,
    weather.value.hourly.time.findIndex(
      t => t === currentHourStr
    )
  );

  const sunEvents = [];
  if (weather.value.daily) {
    weather.value.daily.sunrise.forEach(time => sunEvents.push({ type: 'sunrise', fullTime: time, icon: sunriseIconUrl, label: 'Aufgang' }));
    weather.value.daily.sunset.forEach(time => sunEvents.push({ type: 'sunset', fullTime: time, icon: sunsetIconUrl, label: 'Untergang' }));
  }

  const list = [];
  let lastSeenDay = null; // Hilfsvariable, um den Tageswechsel zu erkennen

  // 48 Stunden (49 Indizes mit Startstunde)
  for (let i = 0; i < 49; i++) {
    const idx = startIndex + i;
    const currentStr = weather.value.hourly.time[idx];
    if (!currentStr) break;
    const nextStr = weather.value.hourly.time[idx + 1];

    const datePart = currentStr.slice(0, 10); // Format: "YYYY-MM-DD"
    const timePart = currentStr.slice(11, 16); // Format: "HH:MM"

    // Prüfen, ob ein neuer Tag beginnt
    let dayLabel = "";
    if (datePart !== lastSeenDay) {
      lastSeenDay = datePart;

      const todayStr = currentLocalTime.slice(0, 10);
      const tomorrowStr = new Date(new Date(todayStr).setDate(new Date(todayStr).getDate() + 1)).toISOString().slice(0, 10);

      if (datePart === todayStr) {
        dayLabel = 'HEUTE';
      } else if (datePart === tomorrowStr) {
        dayLabel = 'MORGEN';
      } else {
        dayLabel = new Date(`${datePart}T12:00:00`).toLocaleDateString('de-DE', { weekday: 'short' }).toUpperCase();
      }
    }

    list.push({
      type: 'weather',
      time: timePart,
      dayLabel: dayLabel, // Wird nur gesetzt, wenn sich der Tag ändert!
      temp: Math.round(weather.value.hourly.temperature_2m[idx]),
      prob: weather.value.hourly.precipitation_probability[idx],
      precipitation: weather.value.hourly.precipitation[idx],
      icon: getWeatherIcon(
        weather.value.hourly.weather_code[idx],
        weather.value.hourly.is_day[idx],
        weather.value.hourly.precipitation[idx]
      ),
      description: weatherDescriptions[weather.value.hourly.weather_code[idx]] || "Aktuell"
    });

    if (nextStr) {
      sunEvents.forEach(event => {
        if (event.fullTime >= currentStr && event.fullTime < nextStr) {
          list.push({
            type: event.type,
            time: event.fullTime.slice(11, 16),
            label: event.label,
            icon: event.icon
          });
        }
      });
    }
  }
  return list;
});

// Hilfsfunktion: Ermittelt das passende Icon anhand von Phänomen (Gewitter/Schnee) oder Regenmenge
const getPeriodWeatherIcon = (indices, isDay) => {
  if (!indices?.length || !weather.value?.hourly) return null;

  const hourly = weather.value.hourly;
  const codes = indices.map(i => hourly.weather_code[i]);
  const totalPrecip = indices.reduce((sum, i) => sum + (hourly.precipitation[i] || 0), 0);
  const avgClouds = indices.reduce((sum, i) => sum + (hourly.cloud_cover?.[i] || 50), 0) / indices.length;

  // 1. Priorität: GEWITTER (WMO 95, 96, 97, 99)
  const thunderCode = codes.find(c => [95, 96, 97, 99].includes(c));
  if (thunderCode) {
    return getWeatherIcon(thunderCode, isDay, totalPrecip, avgClouds);
  }

  // 2. Priorität: SCHNEE (WMO 71, 73, 75, 77, 85, 86)
  const snowCode = codes.find(c => [71, 73, 75, 77, 85, 86].includes(c));
  if (snowCode && totalPrecip >= 0.2) {
    if (totalPrecip >= 4.0) return getWeatherIcon(75, isDay); // starker Schnee
    if (totalPrecip >= 1.5) return getWeatherIcon(73, isDay); // mäßiger Schnee
    return getWeatherIcon(71, isDay);                         // leichter Schnee
  }

  // 3. Priorität: REGEN NACH MENGE (Schwellenwert-Logik)
  if (totalPrecip >= 5.0) {
    // Starker Regen
    return getWeatherIcon(65, isDay, totalPrecip, avgClouds);
  } else if (totalPrecip >= 1.5) {
    // Mäßiger Regen
    return getWeatherIcon(63, isDay, totalPrecip, avgClouds);
  } else if (totalPrecip >= 0.2) {
    // Leichter Regen / Nieselregen
    return getWeatherIcon(61, isDay, totalPrecip, avgClouds);
  }

  // 4. Priorität: NEBEL (WMO 45, 48)
  const fogCount = codes.filter(c => [45, 48].includes(c)).length;
  if (fogCount / codes.length >= 0.4) {
    return getWeatherIcon(45, isDay, 0, avgClouds);
  }

  // 5. TROCKEN -> Nach durchschnittlicher Bewölkung bestimmen
  // 0: Klar (< 20%), 1: Überwiegend klar (< 40%), 2: Bewölkt (< 70%), 3: Bedeckt (>= 70%)
  if (avgClouds < 20) return getWeatherIcon(0, isDay);
  if (avgClouds < 50) return getWeatherIcon(1, isDay);
  if (avgClouds < 80) return getWeatherIcon(2, isDay);
  return getWeatherIcon(3, isDay);
};

const dailyData = computed(() => {
  if (!weather.value?.daily || !weather.value?.hourly) return [];

  const daily = weather.value.daily;
  const hourly = weather.value.hourly;

  return daily.time.slice(0, 7).map((date, dayIndex) => {
    const sunrise = daily.sunrise[dayIndex];
    const sunset = daily.sunset[dayIndex];
    const nextSunrise = daily.sunrise[dayIndex + 1] ||
      new Date(new Date(sunrise).getTime() + 24 * 60 * 60 * 1000).toISOString().slice(0, 16);

    const dayIndices = [];
    const nightIndices = [];

    hourly.time.forEach((timeStr, index) => {
      if (timeStr >= sunrise && timeStr < sunset) {
        dayIndices.push(index);
      }
      else if (timeStr >= sunset && timeStr < nextSunrise) {
        nightIndices.push(index);
      }
    });

    const dayRain = dayIndices.reduce((sum, idx) => sum + (hourly.precipitation[idx] || 0), 0);
    const nightRain = nightIndices.reduce((sum, idx) => sum + (hourly.precipitation[idx] || 0), 0);

    const totalPeriodRain = Math.round((dayRain + nightRain) * 10) / 10;

    const dayIcon = getPeriodWeatherIcon(dayIndices, 1);
    const nightIcon = getPeriodWeatherIcon(nightIndices, 0);

    const dayName = new Date(`${date}T12:00:00`).toLocaleDateString('de-DE', { weekday: 'short' });

    return {
      date,
      day: dayName,
      tempMax: Math.round(daily.temperature_2m_max[dayIndex]),
      tempMin: Math.round(daily.temperature_2m_min[dayIndex]),
      precipitation: totalPeriodRain,
      dayRain: Math.round(dayRain * 10) / 10,
      nightRain: Math.round(nightRain * 10) / 10,
      dayIcon,
      nightIcon
    };
  });
});


</script>

<template>
  <div class="weather-app" :class="{ dark: isDarkMode }">

    <!-- OBERE LEISTE: Lucide Menü-Icon und aktueller Stadtname -->
    <div class="app-top-bar">
      <button class="menu-icon-btn" @click.stop="isMenuOpen = true" aria-label="Menü öffnen">
        <svg class="lucide-icon" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor"
          stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <line x1="4" x2="20" y1="12" y2="12" />
          <line x1="4" x2="20" y1="6" y2="6" />
          <line x1="4" x2="20" y1="18" y2="18" />
        </svg>
      </button>
      <div class="current-bar-title" :class="cityTitleSizeClass">
        <h2 class="city-title-heading">{{ selectedCity?.name || 'Lade...' }}</h2>
        <svg v-if="selectedCity?.isCurrentLocation && geoPermissionState === 'denied'"
          class="lucide-icon title-pin-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"
          stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M12.75 7.09a3 3 0 0 1 2.16 2.16" />
          <path
            d="M17.072 17.072c-1.634 2.17-3.527 3.912-4.471 4.727a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 1.432-4.568" />
          <path d="m2 2 20 20" />
          <path d="M8.475 2.818A8 8 0 0 1 20 10c0 1.183-.31 2.377-.81 3.533" />
          <path d="M9.13 9.13a3 3 0 0 0 3.74 3.74" />
        </svg>
        <svg v-else-if="selectedCity?.isCurrentLocation" class="lucide-icon title-pin-icon" viewBox="0 0 24 24"
          fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"
          aria-hidden="true">
          <path
            d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0" />
          <circle cx="12" cy="10" r="3" />
        </svg>
      </div>
    </div>

    <!-- AUFKLAPPMENÜ -->
    <div v-if="isMenuOpen" class="side-menu-overlay" :class="{ 'closing': isMenuClosing }" @click.self="closeMenu">
      <div class="side-menu" :class="{ 'closing': isMenuClosing }">

        <div class="side-menu-header">
          <span class="side-menu-title">Orte</span>
          <button class="close-menu-btn" @click="closeMenu" aria-label="Menü schließen">
            <svg class="lucide-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
              stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M18 6 6 18" />
              <path d="m6 6 12 12" />
            </svg>
          </button>
        </div>

        <!-- Suchleiste ohne Standort-Button -->
        <div class="search-container">
          <div class="search-input-wrap">
            <svg class="lucide-icon search-leading-icon" width="16" height="16" viewBox="0 0 24 24" fill="none"
              stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="11" cy="11" r="8" />
              <path d="m21 21-4.3-4.3" />
            </svg>
            <input :value="searchText" @input="onSearchInput" type="text" class="city-search"
              placeholder="Stadt suchen..." autocomplete="off" autocorrect="off" spellcheck="false"
              enterkeyhint="search" />
            <button v-if="searchText" class="search-clear-btn" @click="clearSearch" aria-label="Suche leeren">
              <svg class="lucide-icon" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M18 6 6 18" />
                <path d="m6 6 12 12" />
              </svg>
            </button>
          </div>

          <div v-if="searchResults.length > 0" class="search-results">
            <div v-for="city in searchResults" :key="city.id" class="search-result" @click="selectSearchCity(city)">
              <strong>{{ city.name }}</strong>
              <span>{{ city.country }} <template v-if="city.admin1">· {{ city.admin1 }}</template></span>
            </div>
          </div>
        </div>

        <!-- ABGETRENNTER BEREICH GANZ OBEN: Zuletzt gesuchte Stadt -->
        <div v-if="lastSearchedCity" class="menu-section searched-section">
          <div class="menu-section-header">
            <span class="menu-section-label">Zuletzt gesucht</span>
          </div>
          <div class="menu-city-row"
            :class="{ 'is-active': selectedCity && !selectedCity.isCurrentLocation && isSamePlace(selectedCity, lastSearchedCity) }"
            @click="selectLastSearchedCity">
            <div class="city-row-content">
              <div class="city-text-wrap">
                <span class="city-name">{{ lastSearchedCity.name }}</span>
                <span v-if="lastSearchedCity.country || lastSearchedCity.admin1" class="city-subtitle">
                  {{ lastSearchedCity.country }}<template v-if="lastSearchedCity.admin1"> · {{ lastSearchedCity.admin1
                    }}</template>
                </span>
              </div>
            </div>
            <button v-if="!isCitySaved(lastSearchedCity)" class="action-icon-btn"
              @click="addCityToSaved(lastSearchedCity, $event)" title="Zur Liste hinzufügen">
              <svg class="lucide-icon" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 12h14" />
                <path d="M12 5v14" />
              </svg>
            </button>
          </div>
        </div>

        <div class="menu-separator"></div>

        <!-- STÄDTELISTE: Ganz oben die Standortstadt, darunter gespeicherte Städte -->
        <div class="menu-section">
          <div class="menu-section-header">
            <span class="menu-section-label">Meine Städte</span>
            <button v-if="savedCities.length > 0" class="edit-toggle-btn" @click="isEditingSaved = !isEditingSaved">
              <svg v-if="isEditingSaved" class="lucide-icon" width="14" height="14" viewBox="0 0 24 24" fill="none"
                stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M20 6 9 17l-5-5" />
              </svg>
              <svg v-else class="lucide-icon" width="14" height="14" viewBox="0 0 24 24" fill="none"
                stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path
                  d="M21.174 6.812a1 1 0 0 0-3.986-3.987L3.842 16.174a2 2 0 0 0-.5.83l-1.321 4.352a.5.5 0 0 0 .623.622l4.353-1.32a2 2 0 0 0 .83-.497z" />
              </svg>
              <span>{{ isEditingSaved ? 'Fertig' : 'Bearbeiten' }}</span>
            </button>
          </div>

          <div class="saved-cities-container">
            <!-- Standortstadt (mit Untertitel und Hinzufügen-Button) -->
            <div v-if="currentLocation" class="menu-city-row location-city-row"
              :class="{ 'is-active': selectedCity?.isCurrentLocation }" @click="selectLocationCity">
              <div class="city-row-content">
                <div class="city-text-wrap">
                  <div class="city-name-row">
                    <span class="city-name">{{ currentLocation.name }}</span>
                    <svg v-if="geoPermissionState === 'denied'" class="lucide-icon menu-pin-icon" viewBox="0 0 24 24"
                      fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                      aria-hidden="true">
                      <path d="M12.75 7.09a3 3 0 0 1 2.16 2.16" />
                      <path
                        d="M17.072 17.072c-1.634 2.17-3.527 3.912-4.471 4.727a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 1.432-4.568" />
                      <path d="m2 2 20 20" />
                      <path d="M8.475 2.818A8 8 0 0 1 20 10c0 1.183-.31 2.377-.81 3.533" />
                      <path d="M9.13 9.13a3 3 0 0 0 3.74 3.74" />
                    </svg>
                    <svg v-else class="lucide-icon menu-pin-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                      stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                      <path
                        d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0" />
                      <circle cx="12" cy="10" r="3" />
                    </svg>
                  </div>
                  <span v-if="currentLocation.country || currentLocation.admin1" class="city-subtitle">
                    {{ currentLocation.country }}<template v-if="currentLocation.admin1"> · {{ currentLocation.admin1 }}</template>
                  </span>
                </div>
              </div>

              <!-- Hinzufügen-Button (erscheint nur, wenn die Standortstadt noch nicht gespeichert ist) -->
              <button v-if="!isCitySaved(currentLocation)" class="action-icon-btn"
                @click="addCityToSaved(currentLocation, $event)" title="Standort zur Liste hinzufügen"
                aria-label="Standort zur Liste hinzufügen">
                <svg class="lucide-icon" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                  stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M5 12h14" />
                  <path d="M12 5v14" />
                </svg>
              </button>
            </div>
            <!-- Gespeicherte Städte darunter -->
            <div v-if="savedCities.length === 0" class="no-cities-hint">Keine gespeicherten Städte</div>

            <div v-for="(city, index) in savedCities" :key="getCityKey(city)" class="menu-city-row" :class="{
              'is-active': selectedCity && !selectedCity.isCurrentLocation && isSamePlace(selectedCity, city),
              'is-editing': isEditingSaved
            }" @click="selectSavedCity(city)">
              <div class="city-row-content">
                <div class="city-text-wrap">
                  <span class="city-name">{{ city.name }}</span>
                  <span v-if="city.country || city.admin1" class="city-subtitle">
                    {{ city.country }}<template v-if="city.admin1"> · {{ city.admin1 }}</template>
                  </span>
                </div>
              </div>

              <!-- Löschen-Button erscheint sauber im Bearbeiten-Modus (Variante B) -->
              <button v-if="isEditingSaved" class="delete-city-btn" @click="removeSavedCity(index, $event)"
                title="Stadt löschen" aria-label="Stadt löschen">
                <svg class="lucide-icon" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                  stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M3 6h18" />
                  <path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6" />
                  <path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2" />
                  <line x1="10" x2="10" y1="11" y2="17" />
                  <line x1="14" x2="14" y1="11" y2="17" />
                </svg>
              </button>
            </div>
          </div>
        </div>

      </div>
    </div>

    <Transition name="weather-fade" mode="out-in" appear>
      <div
        v-if="weather && hourlyData.length > 0"
        :key="getCityKey(selectedCity)"
        class="weather-content"
        :class="{ 'is-refreshing': isRefreshingWeather, 'just-refreshed': justRefreshed }"
      >
        <div class="current-weather-card">
          <div class="current-details">
            <span class="current-temp" style="font-weight: bold;">
              <img :src="hourlyData[0].icon" alt=" " class="current-icon"
                style="height: 75px; width: 75px; margin-bottom: -25px;" />
              {{ hourlyData[0].temp }}{{ weather.hourly_units.temperature_2m }}
            </span>
          </div>
          <div class="current-info">
            <p class="current-weather">{{ hourlyData[0]?.description }}</p>
          </div>
          <br>
          <span class="current-apparent-temperature">Gefühlt wie {{ Math.round(weather.current.apparent_temperature) }}{{
            weather.hourly_units.temperature_2m }}</span>
        </div>

        <h2 class="forecast-title">48-Stunden-Vorhersage</h2>

        <div class="weather-box">
          <div v-for="(hour, index) in hourlyData" :key="index" class="hour-box" :class="hour.type">
            <!-- Wenn es eine normale Wetterstunde ist -->
            <template v-if="hour.type === 'weather'">
              <div class="badge-wrapper">
                <span v-if="hour.dayLabel" class="day-badge">{{ hour.dayLabel }}</span>
              </div>
              <span class="time">{{ hour.time }}</span>
              <img :src="hour.icon" alt="Wetter Icon"
                style="width: 50px; height: 50px; margin: 5px 0; margin-top: -5px; margin-bottom: -5px;" />
              <span class="temperature-box">
                <img :src="thermoIconUrl" alt=" " class="thermo-icon" />
                {{ hour.temp }}{{ weather.hourly_units.temperature_2m }}
              </span>
              <span class="prob-box">
                💧 {{ hour.precipitation }}{{ weather.hourly_units.precipitation }}
              </span>
            </template>

            <template v-else>
              <div class="badge-wrapper">
                <span v-if="hour.dayLabel" class="day-badge">{{ hour.dayLabel }}</span>
              </div>
              <span class="time">{{ hour.time }}</span>
              <img :src="hour.icon" :alt="hour.label"
                style="width: 50px; height: 50px; margin: 5px 0; margin-top: -5px; margin-bottom: -5px;" />
              <span class="sun-label">{{ hour.label }}</span>
              <span class="prob-box" style="visibility: hidden;">💧 0%</span>
            </template>
          </div>
        </div>

        <h2 class="forecast-title">7-Tage-Vorhersage</h2>

        <div class="daily-weather-box">
          <div v-for="(day, index) in dailyData" :key="day.date" class="hour-box daily-box">
            <span class="time">
              {{ index === 0 ? 'Heute' : `${day.day} ${new Date(day.date + 'T12:00:00').toLocaleDateString('de-DE', {
                day: '2-digit',
                month: '2-digit'
              })}` }}
            </span>

            <div class="daily-icons">
              <img :src="day.dayIcon" alt="Tag" class="daily-icon" />
              <img :src="day.nightIcon" alt="Nacht" class="daily-icon" />
            </div>

            <span class="temperature-box daily-temperature">
              <span class="temp-max">
                {{ day.tempMax }}{{ weather.daily_units.temperature_2m_max }}
              </span>
              <span class="temp-separator">/</span>
              <span class="temp-min">
                {{ day.tempMin }}{{ weather.daily_units.temperature_2m_min }}
              </span>
            </span>

            <span class="prob-box">
              💧 {{ day.precipitation }}{{ weather.daily_units.precipitation_sum }}
            </span>
          </div>
        </div>

        <!-- DEZENTER FOOTER: Aktualisierungszeit & Theme-Toggle rechts -->
        <div class="app-footer">
          <!-- Zentrierter Bereich -->
          <div class="footer-center">
            <span class="last-updated-text">
              <template v-if="formattedLastUpdated">Aktualisiert: {{ formattedLastUpdated }}</template>
            </span>
            <button class="refresh-weather-btn" :class="{ 'spinning': isRefreshingWeather }" :disabled="isRefreshingWeather"
              @click="refreshAllCitiesWeather" title="Wetterdaten aller Städte aktualisieren"
              aria-label="Alle Wetterdaten aktualisieren">
              <svg class="lucide-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8" />
                <path d="M21 3v5h-5" />
                <path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16" />
                <path d="M8 16H3v5" />
              </svg>
            </button>
          </div>

          <!-- Rechts in der Ecke: Durchklickbarer Theme-Button -->
          <button class="theme-toggle-btn" @click="cycleTheme" :title="themeTitles[themeMode]"
            :aria-label="themeTitles[themeMode]">
            <!-- 1. System-Icon (Monitor) -->
            <svg v-if="themeMode === 'system'" class="lucide-icon" width="15" height="15" viewBox="0 0 24 24" fill="none"
              stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect width="20" height="14" x="2" y="3" rx="2" />
              <line x1="8" x2="16" y1="21" y2="21" />
              <line x1="12" x2="12" y1="17" y2="21" />
            </svg>

            <!-- 2. Helles Icon (Sonne) -->
            <svg v-else-if="themeMode === 'light'" class="lucide-icon" width="15" height="15" viewBox="0 0 24 24"
              fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="4" />
              <path d="M12 2v2" />
              <path d="M12 20v2" />
              <path d="m4.93 4.93 1.41 1.41" />
              <path d="m17.66 17.66 1.41 1.41" />
              <path d="M2 12h2" />
              <path d="M20 12h2" />
              <path d="m6.34 17.66-1.41 1.41" />
              <path d="m19.07 4.93-1.41 1.41" />
            </svg>

            <!-- 3. Dunkles Icon (Mond) -->
            <svg v-else class="lucide-icon" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor"
              stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z" />
            </svg>
          </button>
        </div>
      </div>

      <div v-else key="loading" class="weather-loading-state">
        Wetterdaten werden geladen…
      </div>
    </Transition>

    <!-- DEZENTES POPUP-BADGE (TOAST) -->
    <div v-if="statusToast" class="status-toast" :class="statusToast.type" @click="dismissToast">
      <svg class="lucide-icon toast-icon" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor"
        stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="12" cy="12" r="10" />
        <line x1="12" x2="12" y1="8" y2="12" />
        <line x1="12" x2="12.01" y1="16" y2="16" />
      </svg>
      <div class="toast-content">
        <span>{{ statusToast.message }}</span>
        <component v-if="statusToast.showGeoRecovery && supportsGeolocationElement" :is="'geolocation'"
          class="native-geo-btn" @click.stop @location="handleGeolocationElement" />
      </div>
    </div>


  </div>

</template>

<style scoped>
.weather-app {
  width: 100%;
  max-width: 600px;
  margin: 0px auto;
  display: flex;
  flex-direction: column;
  gap: 15px;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: #1e293b;
}

/* =========================================================
   STUNDENVORHERSAGE
   ========================================================= */
.weather-box {
  width: 100%;
  display: flex;
  gap: 8px;
  padding: 10px 4px;
  overflow-x: auto;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}

.hour-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  text-align: center;
  padding: 14px 10px;
  background: #ffffff;
  border: 1px solid #f1f5f9;
  border-radius: 14px;
  min-width: 85px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
  transition: transform 0.2s, box-shadow 0.2s, background-color 0.2s, border-color 0.2s;
}

.hour-box:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08);
}

.time {
  font-size: 0.85rem;
  font-weight: 600;
  color: #64748b;
}

.temperature-box {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.05rem;
  font-weight: 700;
  color: #1e293b;
  height: 32px;
}

.thermo-icon {
  width: 24px;
  height: 24px;
  margin-right: -4px;
}

.prob-box {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #0284c7;
  white-space: nowrap;
}

/* =========================================================
   SONNENAUFGANG / SONNENUNTERGANG
   ========================================================= */
.sunrise,
.sunset {
  border: 1px solid #fef08a;
  box-shadow: 0 4px 6px -1px rgba(234, 179, 8, 0.05);
}

.sunrise {
  background: linear-gradient(180deg, #fffdf5 0%, #fefce8 100%);
}

.sunset {
  background: linear-gradient(180deg, #fffaf8 0%, #ffedd5 100%);
}

.sun-label {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 32px;
  font-size: 0.8rem;
  font-weight: 700;
}

.sunrise .sun-label {
  color: #d97706;
}

.sunset .sun-label {
  color: #ea580c;
}

.current-temp {
  font-size: xx-large;
}

.current-apparent-temperature {
  font-size: medium;
}

/* =========================================================
   7-TAGE-VORHERSAGE
   ========================================================= */
.daily-weather-box {
  width: 100%;
  display: flex;
  gap: 8px;
  padding: 10px 4px;
  overflow-x: auto;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}

.daily-box {
  min-width: 100px;
}

.daily-temperature {
  gap: 3px;
}

.temp-max {
  color: #1e293b;
  font-weight: 700;
}

.temp-separator {
  color: #94a3b8;
  font-weight: 400;
}

.temp-min {
  color: #64748b;
  font-weight: 600;
}

.daily-icons {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 2px;
  height: 55px;
}

.daily-icon {
  width: 42px;
  height: 42px;
}

.forecast-title {
  margin: 5px 4px 0;
  padding-bottom: 6px;
  font-size: 1.1rem;
  font-weight: 700;
  color: #1e293b;
  border-bottom: 1px solid #e2e8f0;
}

.lucide-icon {
  display: block;
  flex-shrink: 0;
}

.app-top-bar {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 4px 4px;
}

.menu-icon-btn {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #1e293b;
  width: 38px;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.04);
  transition: background-color 0.15s, border-color 0.15s;
}

.menu-icon-btn:hover {
  background: #f8fafc;
  border-color: #cbd5e1;
}

.current-bar-title {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
  flex: 1;
}

.city-title-heading {
  margin: 0;
  font-size: 1.4rem;
  font-weight: 700;
  line-height: 1.2;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  overflow-wrap: break-word;
  word-break: break-word;
}

.current-bar-title.title-sm .city-title-heading {
  font-size: 1.18rem;
}

.current-bar-title.title-xs .city-title-heading {
  font-size: 1.02rem;
}

.title-pin-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  color: currentColor;
}

.side-menu-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.3);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  z-index: 3000;
  display: flex;
  justify-content: flex-start;
  animation: fadeInOverlay 0.2s ease forwards;
}

.side-menu-overlay.closing {
  animation: fadeOutOverlay 0.2s ease forwards;
}

@keyframes fadeInOverlay {
  from { background-color: transparent; }
}

@keyframes fadeOutOverlay {
  to { background-color: transparent; }
}

.side-menu {
  width: 86%;
  max-width: 340px;
  height: 100%;
  background: #f8fafc;
  box-shadow: 4px 0 24px rgba(0, 0, 0, 0.14);
  padding: 18px 14px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 12px;
  overflow-y: auto;
  animation: slideInLeft 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.side-menu.closing {
  animation: slideOutLeft 0.2s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}



@keyframes slideInLeft {
  from {
    transform: translateX(-100%);
  }

  to {
    transform: translateX(0);
  }
}

@keyframes slideOutLeft {
  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(-100%);
  }
}

.side-menu-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 2px;
}

.side-menu-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: #1e293b;
}

.close-menu-btn {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #64748b;
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background-color 0.15s, color 0.15s;
}

.close-menu-btn:hover {
  background: #f1f5f9;
  color: #1e293b;
}

/* Suche */
.search-container {
  position: relative;
  width: 100%;
}

.search-input-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

.search-leading-icon {
  position: absolute;
  left: 11px;
  color: #94a3b8;
  pointer-events: none;
}

.city-search {
  width: 100%;
  height: 42px;
  padding: 0 34px 0 34px;
  box-sizing: border-box;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  background-color: #ffffff;
  color: #1e293b;
  font-size: 0.95rem;
  outline: none;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
  transition: border-color 0.2s, box-shadow 0.2s;
}

.city-search::placeholder {
  color: #94a3b8;
}

.city-search:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.14);
}

.search-clear-btn {
  position: absolute;
  right: 8px;
  background: none;
  border: none;
  color: #94a3b8;
  width: 24px;
  height: 24px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.search-clear-btn:hover {
  color: #1e293b;
  background: #f1f5f9;
}

.search-results {
  position: absolute;
  top: calc(100% + 6px);
  left: 0;
  right: 0;
  max-height: 240px;
  overflow-y: auto;
  z-index: 1000;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
}

.search-result {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 10px 12px;
  cursor: pointer;
  border-bottom: 1px solid #f1f5f9;
  transition: background-color 0.15s;
}

.search-result:last-child {
  border-bottom: none;
}

.search-result:hover {
  background: #f8fafc;
}

.search-result strong {
  color: #1e293b;
  font-size: 0.92rem;
}

.search-result span {
  font-size: 0.78rem;
  color: #64748b;
}

/* Sektionen & Städte-Karten im Menü */
.menu-section {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.searched-section {
  padding-top: 2px;
}

.menu-section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 4px;
}

.menu-section-label {
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.6px;
  color: #64748b;
}

.edit-toggle-btn {
  display: flex;
  align-items: center;
  gap: 4px;
  background: none;
  border: none;
  color: #0284c7;
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  padding: 3px 6px;
  border-radius: 6px;
  transition: background-color 0.15s;
}

.edit-toggle-btn:hover {
  background: #e0f2fe;
}

.menu-separator {
  height: 1px;
  background-color: #e2e8f0;
  width: 100%;
  margin: 2px 0;
}

.saved-cities-container {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding-bottom: 24px;
}

.menu-city-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 11px 12px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
  transition: background-color 0.15s, border-color 0.15s, transform 0.1s;
}

.menu-city-row:hover {
  background: #ffffff;
  border-color: #cbd5e1;
}

.menu-city-row.is-active {
  background: #f0f9ff;
  border-color: #7dd3fc;
}

.menu-city-row.is-editing {
  cursor: default;
}

.city-row-content {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  min-width: 0;
  min-height: 30px;
  color: #1e293b;
  font-size: 0.94rem;
}

.city-name-row {
  display: flex;
  align-items: center;
  gap: 5px;
  min-width: 0;
}

.menu-pin-icon {
  width: 0.95em;
  height: 0.95em;
  flex-shrink: 0;
  color: currentColor;
}

.city-name {
  font-weight: 600;
  color: #1e293b;
  font-size: 0.94rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.action-icon-btn {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #334155;
  width: 30px;
  height: 30px;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: background-color 0.15s, color 0.15s, border-color 0.15s;
}

.action-icon-btn:hover:not(:disabled) {
  background: #3b82f6;
  color: #ffffff;
  border-color: #3b82f6;
}

.action-icon-btn.is-saved {
  background: #e0f2fe;
  border-color: #bae6fd;
  color: #0284c7;
  cursor: default;
}

.delete-city-btn {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #ef4444;
  width: 30px;
  height: 30px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  flex-shrink: 0;
  transition: background-color 0.15s, color 0.15s;
}

.delete-city-btn:hover {
  background: #ef4444;
  color: #ffffff;
  border-color: #ef4444;
}

.no-cities-hint {
  font-size: 0.84rem;
  color: #94a3b8;
  text-align: center;
  padding: 12px 8px;
  font-style: italic;
}

/* Container für Name + Untertitel untereinander */
.city-text-wrap {
  display: flex;
  flex-direction: column;
  min-width: 0;
  gap: 1px;
}

/* Dezenter Untertitel (Land · Region) */
.city-subtitle {
  font-size: 0.74rem;
  color: #64748b;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  line-height: 1.2;
}


/* Footer mit zentriertem Status & Button rechts in der Ecke */
.app-footer {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6px 6px 18px;
  color: #64748b;
  font-size: 0.78rem;
}

.footer-center {
  display: flex;
  align-items: center;
  gap: 8px;
}

/* Der Theme-Button: Rechts platziert, dezent umrandet & runder */
.theme-toggle-btn {
  position: absolute;
  right: 6px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  color: #64748b;
  width: 30px;
  height: 30px;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
  transition: all 0.15s ease;
}

.theme-toggle-btn:hover {
  background: #f8fafc;
  color: #0284c7;
  border-color: #cbd5e1;
  transform: translateY(-1px);
}

.refresh-weather-btn {
  background: none;
  border: 1px solid transparent;
  color: #64748b;
  width: 28px;
  height: 28px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background-color 0.15s, color 0.15s;
}

.refresh-weather-btn:hover:not(:disabled) {
  background: #f1f5f9;
  color: #1e293b;
}

.refresh-weather-btn.spinning .lucide-icon {
  animation: spinRefresh 0.8s linear infinite;
}

@keyframes spinRefresh {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}

/* Dezentes Popup-Badge (Toast) */
.status-toast {
  position: fixed;
  bottom: 16px;
  left: 16px;
  right: 16px;
  margin: 0 auto;
  width: fit-content;
  z-index: 4000;
  display: flex;
  align-items: center;
  gap: 6px;
  max-width: calc(100vw - 32px);
  padding: 7px 11px;
  border-radius: 10px;
  background: #1e293b;
  color: #f8fafc;
  font-size: 0.8rem;
  font-weight: 500;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
  cursor: pointer;
  animation: toastFadeIn 0.2s ease forwards;
}

.status-toast.warning {
  background: #fffbeb;
  color: #92400e;
  border: 1px solid #fde68a;
}

.toast-icon {
  flex-shrink: 0;
}

.toast-content {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.native-geo-btn {
  background-color: #fef3c7;
  color: #78350f;
  border: 1px solid #f59e0b;
  border-radius: 7px;
  padding: 4px 9px;
  font-size: 13px;
  font-weight: 600;
  line-height: 1.2;
  cursor: pointer;
}

@keyframes toastFadeIn {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

.badge-wrapper {
  height: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 2px;
}

.day-badge {
  font-size: 0.6rem;
  font-weight: 700;
  background: #e0f2fe;
  color: #0369a1;
  padding: 3px 5px;
  border-radius: 4px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  line-height: 1.2;
}


/* Standard: Hellmodus für den gesamten Bildschirm */
:global(html) {
  color-scheme: light;
}

:global(body) {
  background-color: #f8fafc; /* oder #ffffff für reines Weiß */
  color: #1e293b;
  min-height: 100vh;
  margin: 0;
  transition: background-color 0.2s ease, color 0.2s ease;
}

/* Darkmode: Dunkel für den gesamten Bildschirm */
:global(html.dark) {
  color-scheme: dark;
}

:global(html.dark body) {
  background-color: #1c1e22;
  color: #f4f4f5;
}

/* Alle Styles für die Weather-App */
.weather-app.dark {
  color: #f4f4f5;
}

.weather-app.dark .side-menu-overlay {
  background: rgba(0, 0, 0, 0.55);
}

.weather-app.dark .hour-box {
  background: #272a30;
  border-color: #3f444e;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.22);
}

.weather-app.dark .city-subtitle {
  color: #a1a1aa;
}

.weather-app.dark .hour-box:hover {
  background: #30343b;
  box-shadow: 0 10px 18px rgba(0, 0, 0, 0.3);
}

.weather-app.dark .time {
  color: #d4d4d8;
}

.weather-app.dark .temperature-box {
  color: #f4f4f5;
}

.weather-app.dark .prob-box {
  color: #60a5fa;
}

.weather-app.dark .sunrise {
  background: linear-gradient(180deg, #3b331e 0%, #2e2818 100%);
  border-color: #6b5b2b;
}

.weather-app.dark .sunset {
  background: linear-gradient(180deg, #3d2c23 0%, #30221b 100%);
  border-color: #7c4d34;
}
.weather-app.dark .hour-box.sunrise:hover {
  background: linear-gradient(180deg, #4b4024 0%, #3b331d 100%);
  border-color: #927b39;
}

.weather-app.dark .hour-box.sunset:hover {
  background: linear-gradient(180deg, #50382c 0%, #3e2b21 100%);
  border-color: #9e6040;
}

.weather-app.dark .sunrise .sun-label {
  color: #fbbf24;
}

.weather-app.dark .sunset .sun-label {
  color: #fb923c;
}

.weather-app.dark .current-weather,
.weather-app.dark .current-apparent-temperature {
  color: #d4d4d8;
}

.weather-app.dark .temp-max {
  color: #f4f4f5;
}

.weather-app.dark .temp-separator {
  color: #71717a;
}

.weather-app.dark .temp-min {
  color: #d4d4d8;
}

.weather-app.dark .forecast-title {
  color: #f4f4f5;
  border-bottom-color: #3f444e;
}

.weather-app.dark .menu-icon-btn {
  background: #272a30;
  border-color: #3f444e;
  color: #f4f4f5;
}

.weather-app.dark .menu-icon-btn:hover {
  background: #30343b;
  border-color: #525866;
}

.weather-app.dark .side-menu {
  background: #1c1e22;
}

.weather-app.dark .side-menu-title {
  color: #f4f4f5;
}

.weather-app.dark .close-menu-btn {
  background: #272a30;
  border-color: #3f444e;
  color: #d4d4d8;
}

.weather-app.dark .close-menu-btn:hover {
  background: #30343b;
  color: #f4f4f5;
}

.weather-app.dark .search-leading-icon {
  color: #a1a1aa;
}

.weather-app.dark .city-search {
  background-color: #272a30;
  color: #f4f4f5;
  border-color: #3f444e;
}

.weather-app.dark .city-search::placeholder {
  color: #a1a1aa;
}

.weather-app.dark .city-search:focus {
  border-color: #60a5fa;
  box-shadow: 0 0 0 3px rgba(96, 165, 250, 0.22);
}

.weather-app.dark .search-clear-btn {
  color: #a1a1aa;
}

.weather-app.dark .search-clear-btn:hover {
  color: #f4f4f5;
  background: #30343b;
}

.weather-app.dark .search-results {
  background: #272a30;
  border-color: #3f444e;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
}

.weather-app.dark .search-result {
  border-bottom-color: #3f444e;
}

.weather-app.dark .search-result:hover {
  background: #30343b;
}

.weather-app.dark .search-result strong {
  color: #f4f4f5;
}

.weather-app.dark .search-result span {
  color: #d4d4d8;
}

.weather-app.dark .menu-section-label {
  color: #d4d4d8;
}

.weather-app.dark .edit-toggle-btn {
  color: #60a5fa;
}

.weather-app.dark .edit-toggle-btn:hover {
  background: rgba(96, 165, 250, 0.16);
}

.weather-app.dark .menu-separator {
  background-color: #3f444e;
}

.weather-app.dark .menu-city-row {
  background: #272a30;
  border-color: #3f444e;
}

.weather-app.dark .menu-city-row:hover {
  background: #30343b;
  border-color: #525866;
}

.weather-app.dark .menu-city-row.is-active {
  background: #263347;
  border-color: #60a5fa;
}

.weather-app.dark .city-row-content {
  color: #f4f4f5;
}

.weather-app.dark .city-name {
  color: #f4f4f5;
}

.weather-app.dark .action-icon-btn {
  background: #1c1e22;
  border-color: #3f444e;
  color: #f4f4f5;
}

.weather-app.dark .action-icon-btn:hover:not(:disabled) {
  background: #3b82f6;
  color: #ffffff;
  border-color: #3b82f6;
}

.weather-app.dark .action-icon-btn.is-saved {
  background: #263347;
  border-color: #60a5fa;
  color: #60a5fa;
}

.weather-app.dark .delete-city-btn {
  background: rgba(239, 68, 68, 0.16);
  border-color: rgba(248, 113, 113, 0.45);
  color: #fca5a5;
}

.weather-app.dark .delete-city-btn:hover {
  background: #ef4444;
  color: #ffffff;
  border-color: #ef4444;
}

.weather-app.dark .no-cities-hint {
  color: #a1a1aa;
}

.weather-app.dark .app-footer {
  color: #d4d4d8;
}

.weather-app.dark .refresh-weather-btn {
  color: #d4d4d8;
}

.weather-app.dark .refresh-weather-btn:hover:not(:disabled) {
  background: #272a30;
  color: #f4f4f5;
}

.weather-app.dark .theme-toggle-btn {
  background: #272a30;
  border-color: #3f444e;
  color: #d4d4d8;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.weather-app.dark .theme-toggle-btn:hover {
  background: #30343b;
  border-color: #60a5fa;
  color: #60a5fa;
}

.weather-app.dark .status-toast {
  background: #272a30;
  color: #f4f4f5;
  border: 1px solid #3f444e;
}

.weather-app.dark .status-toast.warning {
  background: #3b331e;
  color: #fde68a;
  border-color: #6b5b2b;
}

.weather-app.dark .native-geo-btn {
  background-color: #272a30;
  color: #fde68a;
  border-color: #6b5b2b;
}

.weather-app.dark .day-badge {
  background: #263347;
  color: #60a5fa;
}

.weather-app.dark .weather-box,
.weather-app.dark .daily-weather-box {
  scrollbar-color: #525866 #1c1e22;
}

.weather-app.dark .weather-box::-webkit-scrollbar,
.weather-app.dark .daily-weather-box::-webkit-scrollbar {
  height: 8px;
}

.weather-app.dark .weather-box::-webkit-scrollbar-track,
.weather-app.dark .daily-weather-box::-webkit-scrollbar-track {
  background: #1c1e22;
  border-radius: 10px;
}

.weather-app.dark .weather-box::-webkit-scrollbar-thumb,
.weather-app.dark .daily-weather-box::-webkit-scrollbar-thumb {
  background: #525866;
  border-radius: 10px;
}

.weather-app.dark .weather-box::-webkit-scrollbar-thumb:hover,
.weather-app.dark .daily-weather-box::-webkit-scrollbar-thumb:hover {
  background: #6b7280;
}

/* =========================================================
   SANFTE ÜBERGÄNGE BEIM LADEN / WECHSELN / AKTUALISIEREN
   ========================================================= */
.weather-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
  transition: opacity 0.25s ease, transform 0.25s ease, filter 0.25s ease;
}

.weather-content.is-refreshing {
  opacity: 0.55;
  transform: scale(0.992);
  filter: blur(0.6px);
}

.weather-content.just-refreshed {
  animation: weatherRefreshPop 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}

@keyframes weatherRefreshPop {
  0% {
    opacity: 0.65;
    transform: translateY(4px) scale(0.995);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.weather-fade-enter-active {
  transition: opacity 0.3s cubic-bezier(0.22, 1, 0.36, 1),
              transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
}

.weather-fade-leave-active {
  transition: opacity 0.16s ease, transform 0.16s ease;
}

.weather-fade-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.weather-fade-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

.weather-loading-state {
  min-height: 220px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-size: 0.95rem;
  color: #64748b;
}

.weather-app.dark .weather-loading-state {
  color: #a1a1aa;
}

/* =========================================================
   REDUZIERTE ANIMATIONEN
   ========================================================= */
@media (prefers-reduced-motion: reduce) {

  .hour-box,
  .city-search,
  .location-button,
  .search-result,
  .weather-content,
  .weather-fade-enter-active,
  .weather-fade-leave-active {
    transition: none;
  }

  .weather-content.just-refreshed {
    animation: none;
  }

  .hour-box:hover {
    transform: none;
  }

  .weather-box,
  .daily-weather-box {
    scroll-behavior: auto;
  }
}
</style>
