# Nubelco Inventory · Releases

> 📦 **Repositorio de solo releases.** Aquí no vive código fuente — solo los binarios de distribución de la app **Nubelco Inventory** (Android).

El código fuente está en un repositorio **privado**. Este repo es **público** con un único propósito: alojar los APKs firmados para distribuirlos por sideload sin necesidad de credenciales.

---

## ¿Qué hay en cada release?

| Archivo | Descripción |
|---|---|
| `app-release.apk` | APK de producción, firmado con la clave de release permanente. |

---

## 🤖 Cómo se publican los releases

**No subas nada a mano.** Cada release lo genera automáticamente el CI del repositorio
privado al empujar un tag `vX.Y.Z`:

1. `git tag v1.2.0 && git push origin v1.2.0` (en el repo privado `InventoryApp`)
2. GitHub Actions construye el APK firmado.
3. Publica `app-release.apk` aquí como release `v1.2.0`.

---

<sub>Distribución sideload (fuera de Play Store). Solo Android.</sub>
