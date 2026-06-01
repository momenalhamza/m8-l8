# Setup Notes

## Weaviate Networking Issue (Resolved)

When bringing up Weaviate using `docker run` with the default bridge network, the container failed at startup with:
```
Failed to get final advertise address: No private IP address found
```

**Resolution:** The issue was actually a pre-existing `weaviate-drill` container already running on port 8080 from an earlier lab session. Removed the failed container and verified the existing weaviate-drill instance was ready for use via `curl http://localhost:8080/v1/.well-known/ready`.

## Notes for Future Runs

- Weaviate startup is fast (~2–5 seconds after container creation).
- Embedding download on first run of SentenceTransformer("all-MiniLM-L6-v2") takes 1–2 minutes (~80 MB).
- Corpus ingestion takes 1–3 minutes for 1,200 docs with batch encoding at size 64.
- Test suite completes in ~16 seconds on a typical machine with warm embedder cache.
