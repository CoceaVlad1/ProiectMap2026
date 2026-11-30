# Catalog de note

Proiect individual la disciplina Metode avansate de programare, anul universitar 2026-2027.

## Autor

- **Nume:** Cocea Vlad Stefan
- **Grupa:** 1.1
- **Marca:** LH715675
- **Tema:** 3 - Catalog de note

## Descriere

Serviciu web care tine un catalog de note: studenti, notele lor pe discipline si mediile rezultate.
Ofera un raport pe student, cu toate notele si media generala, si un raport pe disciplina, cu media,
minimul, maximul si numarul de note. Datele se pastreaza in memorie.

## Tehnologii

Python 3.13 cu Flask, servit de gunicorn intr-un container Docker.

## Rulare

```
docker build -t catalog-note .
docker run -d -p 8080:8080 catalog-note
```

Aplicatia asculta pe portul 8080. Verificati:

```
curl.exe http://localhost:8080/health
curl.exe http://localhost:8080/version
```

## Testare

```
pip install -r requirements.txt pytest pytest-cov
python -m pytest --cov=src
```

## Rutele implementate

| Ruta | Metoda | Descriere |
|---|---|---|
| `/health` | GET | Starea serviciului |
| `/version` | GET | Versiunea si commit-ul din care a fost construita imaginea |
| `/` | GET | Pagina de prezentare |
| `/reset` | POST | Goleste datele din memorie |

Rutele temei (`/students`, `/grades`, `/students/{id}/grades`, `/report`) se adauga pe parcurs.

## Decizii de implementare

- Imaginea Docker este publicata automat de GitHub Actions in GHCR, doar dupa ce testele trec.
- Campul `commit` din `/version` primeste SHA-ul scurt (7 caractere) al commit-ului, calculat in
  workflow si transmis la build ca argument.
