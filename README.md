-- DRAFT migration 0002: versioned ideas (idea_id stable across revisions)
-- DO NOT RUN. For review by Raquel and Tom.

-- 0. Look up constraint names first:
-- SELECT name, type_desc, parent_object_id FROM sys.objects
-- WHERE type IN ('PK','F','UQ') AND parent_object_id IN (OBJECT_ID('ideas'),OBJECT_ID('envelopes'),OBJECT_ID('transcripts'),OBJECT_ID('idea_vectors'),OBJECT_ID('outbox'));

-- 1. Drop foreign keys that point at ideas(idea_id), in every child table
ALTER TABLE envelopes DROP CONSTRAINT <fk_envelopes_ideas>;
ALTER TABLE transcripts DROP CONSTRAINT <fk_transcripts_ideas>;
ALTER TABLE idea_vectors DROP CONSTRAINT <fk_idea_vectors_ideas>;
ALTER TABLE outbox DROP CONSTRAINT <fk_outbox_ideas>;   -- confirm outbox has this FK

-- 2. Drop the self-reference (revised_from)
DROP INDEX ind_ideas_revised_from ON ideas;
ALTER TABLE ideas DROP CONSTRAINT <fk_ideas_revised_from>;
ALTER TABLE ideas DROP COLUMN revised_from;

-- 3. Add closed_at (NULL = current version)
ALTER TABLE ideas ADD closed_at datetimeoffset(7) NULL;

-- 4. Replace the primary key with (idea_id, created_at)
ALTER TABLE ideas DROP CONSTRAINT <pk_ideas>;
ALTER TABLE ideas ADD CONSTRAINT pk_ideas PRIMARY KEY (idea_id, created_at);

-- 5. At most one open (current) version per idea
CREATE UNIQUE INDEX ux_ideas_current ON ideas(idea_id) WHERE closed_at IS NULL;

-- 6. Child tables: add the version key and reference (idea_id, created_at)
-- Repeat for envelopes, transcripts, idea_vectors, outbox.
-- Existing rows need a backfill before the NOT NULL is enforced.
-- ALTER TABLE envelopes ADD idea_created_at datetimeoffset(7) NULL;
-- ... backfill from ideas ...
-- ALTER TABLE envelopes ALTER COLUMN idea_created_at datetimeoffset(7) NOT NULL;
-- ALTER TABLE envelopes ADD CONSTRAINT fk_envelopes_ideas FOREIGN KEY (idea_id, idea_created_at) REFERENCES ideas(idea_id, created_at);
-- Primary keys on envelopes, transcripts, idea_vectors must also include idea_created_at.
