Welcome to the Frontend_Movil wiki!

### Como recoger un token 
Ahora es un apartado del body en vez de headers.

Ejemplo con el login:

``` dart

final res = await getConnect.post('https://backend-uf65.onrender.com/api/user/login', {
      "nick":nombre,
      "password":contrasenya
    });

 String token = res.body['token'];
```

### Como enviar un token
Ahora se pasa en headers pero en el campo Authorization:

``` dart
final send = await getConnect.get('https://backend-uf65.onrender.com/api/avatar/getAllAvatars',
            headers: {
              "Authorization": token,
            }
        );
```
