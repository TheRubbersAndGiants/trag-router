# trag-router

Clean URL path and `:param` router for **TRAGScript** HTTP servers.

## Install

```bash
lav add TheRubbersAndGiants/trag-router
```

## Usage

```trag
import { Router } from "trag-router"

const router = new Router()
router.get("/packages/:name", "get_package")
const hit = router.findRoute("GET", "/packages/trag-easing")
if hit.matched { puts("Package: #{hit.params.name}") }
```
