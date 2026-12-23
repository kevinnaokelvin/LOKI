# L.O.K.I. — Licenciamento Operacional por Keys Individuais

Repositório **público** de dados de licenciamento das estações Optix/Kodak EPX. Contém apenas o estado de autorização por operação e por estação — nenhum código-fonte, instalador, dado de cliente ou credencial.

## Operações

| Código | Operação |
|---|---|
| `T` | Tirolesa |
| `M` | Maverick |
| `B` | Bali Park |
| `A` | Audiovisual Bali Park |
| `C` | Caramuru |

## `licenses.json`

```json
{
  "version": 1,
  "updated_at": "ISO-8601",
  "operations": { "T": true, "M": true, "B": true, "A": true, "C": true },
  "devices": { "T-23-ABCDEF123": true },
  "labels": { "T-23-ABCDEF123": "descrição administrativa, opcional" }
}
```

Uma estação só funciona quando a operação **e** o dispositivo estão `true`. Dispositivo ausente do mapa = não autorizado (tela diferente de suspenso). Mudar uma operação para `false` suspende todas as estações daquela operação.

## Edição

Só a conta administrativa (dona deste repositório) deve editar `licenses.json`. As estações clientes só leem o arquivo por HTTPS (`raw.githubusercontent.com`), sem instalar Git, autenticar conta nem guardar token algum.

## Aviso

Este é um identificador operacional simples (liga/desliga por operação e por estação), não um sistema de proteção contra cópia nem de assinatura criptográfica. Não há vínculo de hardware nem verificação de integridade do próprio arquivo além do que o HTTPS garante no transporte.
