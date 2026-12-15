# Testing — Jest & Pytest

Comandos e padrões rápidos para testes em JavaScript/TypeScript e Python.

## Jest

```bash
npm test                      # roda a suíte
npx jest caminho/do.test.ts   # um arquivo
npx jest -t "nome do teste"   # por nome
npx jest --watch              # modo watch
npx jest --coverage           # cobertura
```

```ts
describe("soma", () => {
  it("soma dois números", () => {
    expect(soma(2, 3)).toBe(5);
  });

  it("rejeita entrada inválida", async () => {
    await expect(buscarUsuario(null)).rejects.toThrow("id obrigatório");
  });
});

// Mock de módulo
jest.mock("./api");
const api = jest.mocked(await import("./api"));
api.buscar.mockResolvedValue({ id: 1 });
```

Matchers úteis: `toBe`, `toEqual`, `toContain`, `toThrow`, `toHaveBeenCalledWith`,
`resolves`/`rejects`, `toMatchSnapshot` (use com parcimônia).

## Pytest

```bash
pytest                        # suíte inteira
pytest tests/test_api.py      # um arquivo
pytest -k "login"             # por nome
pytest -x                     # para na primeira falha
pytest --lf                   # só os que falharam por último
pytest --cov=src              # cobertura (pytest-cov)
```

```python
import pytest

def test_soma():
    assert soma(2, 3) == 5

def test_erro():
    with pytest.raises(ValueError, match="id obrigatório"):
        buscar_usuario(None)

@pytest.fixture
def client():
    return TestClient(app)

@pytest.mark.parametrize("entrada,esperado", [(1, 2), (2, 4), (3, 6)])
def test_dobro(entrada, esperado):
    assert dobro(entrada) == esperado
```

## Boas práticas

- Nome do teste descreve comportamento: `test_login_com_senha_errada_retorna_401`.
- Um conceito por teste; arrange/act/assert visíveis.
- Mock só nas fronteiras (rede, relógio, filesystem); lógica pura testa direto.
- Teste que falha de forma intermitente (flaky) é bug: corrija ou remova.
- Cobertura é termômetro, não meta: priorize caminhos críticos e de erro.
