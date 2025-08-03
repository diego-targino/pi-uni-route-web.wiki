## Sumário

- [StudentController](#studentcontroller)
  - [Criar Estudante](#criar-estudante)
  - [Login](#login)
- [AddressController](#addresscontroller)
  - [Criar Endereço](#criar-endereço)
  - [Atualizar Endereço](#atualizar-endereço)
- [BusStopController](#busstopcontroller)
  - [Listar Todos os Pontos de Ônibus](#listar-todos-os-pontos-de-ônibus)
  - [Listar Horários de Parada](#listar-horários-de-parada)

---

## StudentController

### Criar Estudante

- **Endpoint:** `POST /api/Student`
- **Descrição:** Cria um novo estudante.
- **Request Body:**
```json
{
  "name": "string",
  "mail": "string",
  "password": "string"
}
```
- **Respostas:**
  - `201 Created` – Estudante criado com sucesso.
  - `400 Bad Request` – Dados inválidos ou e-mail já cadastrado.

---

### Login

- **Endpoint:** `POST /login`
- **Descrição:** Realiza o login do estudante.
- **Request Body:**
```json
{
  "mail": "string",
  "password": "string"
}
```
- **Respostas:**
  - `200 OK` – Login realizado com sucesso.
    - **Response Body:**
```json
{
  "id": 0,
  "name": "string",
  "mail": "string",
  "token": "string",
  "address": {
    "id": 0,
    "studentId": 0,
    "street": "string",
    "postalCode": "string",
    "latitude": 0,
    "longitude": 0
  }
}
```
  - `400 Bad Request` – Falha no login (credenciais inválidas).

---

## AddressController

### Criar Endereço

- **Endpoint:** `POST /api/Address`
- **Descrição:** Cria um novo endereço para um estudante.
- **Request Body:**
```json
{
  "studentId": 0,
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```
- **Respostas:**
  - `201 Created` – Endereço criado com sucesso.
    - **Response Body:**
```json
{
  "id": 0,
  "studentId": 0,
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```
  - `400 Bad Request` – Dados inválidos.

---

### Atualizar Endereço

- **Endpoint:** `PUT /api/Address/{id}`
- **Descrição:** Atualiza um endereço existente.
- **Parâmetros de Rota:**
  - `id` (long): ID do endereço.
- **Request Body:**
```json
{
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```
- **Respostas:**
  - `200 OK` – Endereço atualizado com sucesso.
    - **Response Body:**
```json
{
  "id": 0,
  "studentId": 0,
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```
  - `400 Bad Request` – Dados inválidos.

---

## BusStopController

### Listar Todos os Pontos de Ônibus

- **Endpoint:** `GET /api/BusStop`
- **Descrição:** Retorna todos os pontos de ônibus cadastrados.
- **Respostas:**
  - `200 OK` – Lista de pontos de ônibus.
    - **Response Body (exemplo):**
```json
[
  {
    "id": 0,
    "name": "string",
    "addressDatails": "string",
    "referencePoint": "string",
    "latitude": 0,
    "longitude": 0
  }
]
```

---

### Listar Horários de Parada

- **Endpoint:** `GET /api/BusStop/{busStopId}/stop-times`
- **Descrição:** Retorna os horários de parada para um ponto de ônibus específico.
- **Parâmetros de Rota:**
  - `busStopId` (long): ID do ponto de ônibus.
- **Respostas:**
  - `200 OK` – Lista de horários de parada.
    - **Response Body (exemplo):**
```json
[
  {
    "id": 0,
    "busType": 0,
    "expectedTime": "00:00:00"
  }
]
```

---

## Modelos de Dados

### CreateStudentModel / CreateStudentDTO

```json
{
  "name": "string",
  "mail": "string",
  "password": "string"
}
```

### LoginModel / LoginDTO

```json
{
  "mail": "string",
  "password": "string"
}
```

### LoginResponseDTO

```json
{
  "id": 0,
  "name": "string",
  "mail": "string",
  "token": "string",
  "address": {
    "id": 0,
    "studentId": 0,
    "street": "string",
    "postalCode": "string",
    "latitude": 0,
    "longitude": 0
  }
}
```

### CreateAddressModel / CreateAddressDTO

```json
{
  "studentId": 0,
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```

### UpdateAddressModel / UpdateAddressDTO

```json
{
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```

### AddressDTO

```json
{
  "id": 0,
  "studentId": 0,
  "street": "string",
  "postalCode": "string",
  "latitude": 0,
  "longitude": 0
}
```

### BusStopDTO

```json
{
  "id": 0,
  "name": "string",
  "addressDatails": "string",
  "referencePoint": "string",
  "latitude": 0,
  "longitude": 0
}
```

### StopTimeDTO

```json
{
  "id": 0,
  "busType": 0,
  "expectedTime": "00:00:00"
}
```

---