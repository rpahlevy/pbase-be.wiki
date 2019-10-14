# Required Header

1. Authorization
   string api_token dalam format bearer token, didapatkan setelah login
   ````
   Authorization: 'Bearer randomstringA-Za-z0-9WithExtraCharacters?'
   ````

   Note. Wajib digunakan di semua path kecuali ['/login']
2. Accept
   string jenis return yg diharapkan dari server
   ````
   Accept: 'application/json'
   ````


# Daftar API untuk pbase

1. POST /login

   API untuk login dan mendapatkan api_token guna mengakses API lainnya. Role yang diperbolehkan login adalah role Admin dan Tenant. Kembalian dari API adalah token dan informasi kapan token tersebut kadaluwarsa.

   - Parameter
      1. form.username : string username
      2. form.password : string password

      Contoh:
      ````
      {
        form: {
          username: 'uname',
          password: 'stronkpassword'
        }
      }
      ````

   - Return
      1. status : int 200-success, 400-username/password salah ... (bisa ditambahkan status lain kalau ada)
      2. data.api_token : string token
      3. data.expires_in : time to expire, seconds to the future

      Contoh:
      ````
      {
        status: 200,
        data: {
          api_token: 'randomstringA-Za-z0-9WithExtraCharacters?',
          expires_in: 604800 #contoh 1 minggu
        }
      }
      ````
2. GET /logger
   - Parameter

      _Tidak ada (ke depan bisa ada tenant_id, logger_id, etc)_

   - Return

      1. status : int 200 success
      2. data.loggers : array logger yang terkait dengan role dari api_token. Role admin mendapatkan semua logger, role tenan hanya mendapatkan logger yang terkait dengan tenant_id

      Contoh:
      ````
      {
        status: 200,
        data: {
          loggers: [{
            sn: '1019-1',
            ... #TO-DO
          }]
        }
      {
      ````
3. GET /logger/:id

   #TO-DO