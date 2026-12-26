# Security Notes

2026-12-26

- Anonymous GET /recipes → 200 OK, returns all recipes including `"Secret family hot sauce"` where `is_public` is false.

- Anonymous PATCH /recipes/1 with JSON body `{"title": "Totally hacked shakshuka"}` → 200 OK, recipe 1 title changed successfully.

- Anonymous DELETE /recipes/2 → 204 No Content, and a following GET /recipes shows that recipe 2 is permanently gone.