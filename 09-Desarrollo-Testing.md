# Testing

| Campo | Valor |
|-------|-------|
| **Framework** | pytest |
| **Directorio** | `tests/` |
| **Config** | `pytest.ini` |

## Configuracion

```ini
# pytest.ini
[pytest]
markers =
    integration: tests that require Alpaca API connection
```

## Archivos de test

| Archivo | Que testea |
|---------|-----------|
| `tests/test_indicators.py` | Los 9 indicadores individuales |
| `tests/test_core.py` | VolatilityFilter, SLIAnalyzer, SignalGenerator, calcular_confianza |
| `tests/test_broker.py` | AlpacaClient, DataFetcher |
| `tests/test_scanner.py` | Scanner completo |
| `tests/test_backtest.py` | Script de backtesting |

## Ejecutar tests

```bash
# Todos los tests
pytest

# Con verbose
pytest -v

# Un archivo especifico
pytest tests/test_core.py

# Una clase especifica
pytest tests/test_core.py::TestVolatilityFilter

# Un test especifico
pytest tests/test_core.py::TestVolatilityFilter::test_passes_when_both_above_5pct

# Excluir tests de integracion (que necesitan Alpaca API)
pytest -m "not integration"

# Con coverage
pytest --cov=. --cov-report=term-missing
```

## Estructura de los tests

### test_indicators.py

Tests unitarios para indicadores individuales usando DataFrames sinteticos:

```python
def _make_uptrend(n=100):
    """Genera serie con tendencia alcista clara."""
    base = np.linspace(50, 150, n)
    noise = np.random.normal(0, 1, n)
    close = pd.Series(base + noise, name='close')
    high = close + np.random.uniform(0.5, 2, n)
    low = close - np.random.uniform(0.5, 2, n)
    return high, low, close
```

| Clase | Tests |
|-------|-------|
| `TestChristmasCross` | `detect` retorna bool, cruce en reversal |
| `TestStochRSI` | `detect` retorna bool, no bullish en downtrend |
| `TestMACD` | `detect` retorna bool |
| `TestDMI` | `detect_cross` retorna bool, `detect_trigger` retorna bool |

### test_core.py

Tests para la logica de negocio:

| Clase | Tests |
|-------|-------|
| `TestVolatilityFilter` | Pasa con >5%, falla con <5%, retorna ranges |
| `TestSLIAnalyzer` | Score 0-9, signals dict, valid flag |
| `TestCalcularConfianza` | ALTA, MEDIA, BAJA, MINIMA, confidence_pct |
| `TestBFFSignalGenerator` | SKIP con baja volatilidad, pasa con alta, result keys |

Ejemplos:

```python
class TestVolatilityFilter:
    vf = VolatilityFilter(BFF_CONFIG['volatility_filter'])

    def test_passes_when_both_above_5pct(self):
        df = _make_weekly_df(75, 71, 80, 76)  # 5.6%, 5.3%
        result = self.vf.check(df)
        assert result['passed'] is True

    def test_fails_when_one_below_5pct(self):
        df = _make_weekly_df(100, 85, 88, 86)  # 17.6%, 2.3%
        result = self.vf.check(df)
        assert result['passed'] is False
```

```python
class TestCalcularConfianza:
    def test_alta(self):
        r = calcular_confianza(5, 8)  # total 13 → ALTA (viejo scoring)
        assert r['level'] == 'ALTA'
        assert r['position_size'] == 1.0
```

## Datos sinteticos

Los tests usan DataFrames sinteticos en lugar de datos reales de Alpaca:

```python
def _make_ohlcv(n=100, seed=42):
    """Genera DataFrame OHLCV sintetico con tendencia alcista."""
    np.random.seed(seed)
    base = np.linspace(50, 150, n)
    close = base + np.random.normal(0, 1, n)
    high = close + np.random.uniform(0.5, 2, n)
    low = close - np.random.uniform(0.5, 2, n)
    return pd.DataFrame({
        'open': close - np.random.uniform(0, 1, n),
        'high': high, 'low': low, 'close': close,
        'volume': np.random.randint(1000, 10000, n)
    })
```

Ventajas:
- No requieren conexion a Alpaca API
- Resultados reproducibles (`seed=42`)
- Rapidos de generar

## Marker: integration

Tests que necesitan conexion a Alpaca se marcan con `@pytest.mark.integration`:

```python
@pytest.mark.integration
def test_real_data_fetch():
    client = AlpacaClient()
    bars = client.get_bars('AAPL', '1D', limit=5)
    assert len(bars) == 5
```

Excluirlos en CI: `pytest -m "not integration"`

## Dependencias de testing

```txt
# requirements.txt
pytest>=7.0.0
pytest-cov>=4.0.0
```

---

**Anterior:** [Setup Local](09-Desarrollo-Setup-Local) | **Siguiente:** [Scripts Utilidad](09-Desarrollo-Scripts-Utilidad) | **Indice:** [Home](Home)
