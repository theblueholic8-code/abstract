```mermaid
flowchart TD
    Start(["POST /local-sip"]) --> Validate["1. Validasi Input<br/>(ownerRef, account, provider)"]
    Validate --> CheckLocalDB["2. Cek Database Lokal<br/>Apakah akun SIP sudah ada?"]
    
    CheckLocalDB -- "Ya (Sudah Ada)" --> LockPassword["Kunci Password menggunakan<br/>Password dari DB Lokal"]
    CheckLocalDB -- "Tidak (Baru)" --> GeneratePassword["Generate Password Baru<br/>(Jika tidak dikirim client)"]
    
    LockPassword --> CheckMagnus["3. Cek Akun di Magnus Billing<br/>(GET /sips/name/{account})"]
    GeneratePassword --> CheckMagnus
    
    CheckMagnus -- "Akun Ditemukan<br/>di Magnus" --> ComparePassword["4a. Bandingkan Password<br/>Lokal vs Magnus (Secret)"]
    CheckMagnus -- "Akun TIDAK Ditemukan" --> CheckLocalAgain{"Apakah akun ini<br/>baru secara lokal?"}
    
    ComparePassword -- "Sama" --> SetAdopted["Set Status = Adopted / Success"]
    ComparePassword -- "Berbeda" --> UpdateMagnus["Update Password Magnus<br/>(PUT /sips/{id})"]
    UpdateMagnus --> SetAdopted
    
    CheckLocalAgain -- "Ya (Baru)" --> QuickProvision["4b. Buat Akun di Magnus<br/>(POST /quick-provision)"]
    CheckLocalAgain -- "Tidak (Lokal Ada,<br/>Magnus Kosong)" --> SetAdopted
    
    QuickProvision --> CheckMagnusStatus
    SetAdopted --> CheckMagnusStatus
    
    CheckMagnusStatus{"Status Magnus<br/>Sukses?"} -- "Gagal" --> Return400["Return 400 Bad Request<br/>(Magnus Error)"]
    CheckMagnusStatus -- "Sukses" --> IsExistingLocal{"5. Apakah Akun<br/>Sudah Eksis di Lokal?"}
    
    IsExistingLocal -- "Ya (Hanya Sinkronisasi)" --> Return200["Return 200 OK<br/>Kembalikan Data Lokal<br/>(Tanpa Provisi Ulang Asterisk)"]
    
    IsExistingLocal -- "Tidak (Akun Baru)" --> AsteriskWorker["6. Provisi Endpoint PJSIP<br/>di Asterisk (via Worker)"]
    
    AsteriskWorker --> SaveDB["7. Simpan ke Database Lokal<br/>(Postgres/JSON)"]
    SaveDB --> Return201["Return 201 Created<br/>Kembalikan Data Baru"]

    %% Styling for endpoints
    classDef endpoint fill:#f96,stroke:#333,stroke-width:2px;
    class Return400,Return200,Return201 endpoint;
```
