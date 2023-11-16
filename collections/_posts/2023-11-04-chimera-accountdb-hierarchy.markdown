---
layout: post
title:  "Chimera AccountDB Hierarchy"
date:   2023-11-04 11:44:57
categories: site
---
{% highlight sql %}
WITH RECURSIVE account_hierarchy(id, level, name, name_path) AS (
	SELECT id, 0, name, ARRAY[name]
	FROM accounts
	WHERE parent_id IS NULL
	
	UNION ALL
	
	SELECT a.id, t0.level + 1, a.name, ARRAY_APPEND(t0.name_path, a.name)
	FROM accounts a
		INNER JOIN account_hierarchy t0 ON t0.id = a.parent_id
)

SELECT id, level, name_path[1] AS category, ARRAY_TO_STRING(name_path, ' > ')
FROM account_hierarchy;
{% endhighlight %}


WITH RECURSIVE account_hierarchy(id, level) AS (
	SELECT id, 0, id as ultimate_parent_id
	FROM accounts
	WHERE parent_id IS NULL
	
	UNION ALL
	
	SELECT a.id, t0.level + 1, t0.ultimate_parent_id
	FROM accounts a
		INNER JOIN account_hierarchy t0 ON t0.id = a.parent_id
)

SELECT id, level, ultimate_parent_id
FROM account_hierarchy;



WITH RECURSIVE account_hierarchy(id, level) AS (
	SELECT id, 0, id as ultimate_parent_id, updated_At
	FROM accounts
	WHERE parent_id IS NULL
	
	UNION ALL
	
	SELECT a.id, t0.level + 1, t0.ultimate_parent_id, GREATEST(a.updated_at, t0.updated_at) as updated_at
	FROM accounts a
		INNER JOIN account_hierarchy t0 ON t0.id = a.parent_id
)

SELECT id, level, ultimate_parent_id, updated_at
FROM account_hierarchy;

DROP VIEW flat_account_view;
DROP MATERIALIZED VIEW flat_account_view;

CREATE MATERIALIZED VIEW flat_account_view AS 
WITH RECURSIVE account_hierarchy(id, level) AS (
	SELECT id, 0, '00000000-0000-0000-0000-000000000000'::uuid AS parent_id, id AS ultimate_parent_id, updated_At
	FROM accounts
	WHERE parent_id IS NULL
	
	UNION ALL
	
	SELECT a.id, t0.level + 1, a.parent_id as parent_id,  t0.ultimate_parent_id, GREATEST(a.updated_at, t0.updated_at) as updated_at
	FROM accounts a
		INNER JOIN account_hierarchy t0 ON t0.id = a.parent_id
)

SELECT id, level, parent_id, ultimate_parent_id, updated_at
FROM account_hierarchy;

REFRESH MATERIALIZED VIEW flat_account_view;

REFRESH MATERIALIZED VIEW CONCURRENTLY flat_account_view;

SELECT * FROM flat_account_view;

SELECT COUNT(*) FROM flat_account_view;

SELECT COUNT(*) FROM accounts;

SELECT * FROM flat_account_view WHERE ultimate_parent_id = 'a8090149-539b-4151-8015-1ac00f2719f9' ORDER BY level;

-- 31 accounts
SELECT * FROM flat_account_view WHERE ultimate_parent_id = '303fa8d4-1678-45a3-8ec3-4e63d798abe1' ORDER BY level;

-- 3 accounts
SELECT * FROM flat_account_view WHERE ultimate_parent_id = 'e09119ea-0804-44ff-a89f-a5d60e26feb0' ORDER BY level;

SELECT * FROM (SELECT ultimate_parent_id, COUNT(*) as num_items FROM flat_account_view GROUP BY ultimate_parent_id) as info ORDER BY info.num_items DESC;

SELECT
   relname AS objectname,
   relkind AS objecttype,
   reltuples AS "#entries", pg_size_pretty(relpages::bigint*8*1024) AS size
   FROM pg_class
   WHERE relpages >= 8
   ORDER BY relpages DESC;
   
with recursive whosYourDaddy as (

  --start with the "anchor" row
  select
    *
  from foo
  where
    id = 9 --parameterize me

  union all

  select
    foo.*
  from foo 
  join whosYourDaddy on whosYourDaddy.parent_id = foo.id
)

select
  *
from whosYourDaddy 
order by
  id;
 
--    id                                      level parent_id                             ultimate_parent_id                      updated_at
-- for 8e066d1d-f915-4bfa-9f8d-f78d505c1eb5	5	2c3c8b79-f066-48d9-a43e-f2c9c5163b75	303fa8d4-1678-45a3-8ec3-4e63d798abe1	2023-11-04 13:52:40.392686

with recursive whosYourDaddy as (

  --start with the "anchor" row
  select
    *
  from flat_account_view
  where
    id = '8e066d1d-f915-4bfa-9f8d-f78d505c1eb5' --parameterize me

  UNION ALL

  SELECT
    flat_account_view.*
  from flat_account_view 
  join (select * from flat_account_view where ultimate_parent_id = '303fa8d4-1678-45a3-8ec3-4e63d798abe1') whosYourDaddy on whosYourDaddy.parent_id = flat_account_view.id
)

select
  *
from whosYourDaddy 
order by
  id;
  
-- ok that's a lot, what about just getting the children join
-- 492c3e5c-a57c-4710-a375-8766061552e8	2	31089971-2d00-4709-8f95-aba5a8ee8d9b	e09119ea-0804-44ff-a89f-a5d60e26feb0	2023-11-04 10:45:36.373149

SELECT * FROM flat_account_view WHERE ultimate_parent_id = 'e09119ea-0804-44ff-a89f-a5d60e26feb0';

SELECT parent.id AS parent_id, parent.level AS parent_level, child.id AS child_id, child.level as child_level
  FROM (SELECT * from flat_account_view WHERE ultimate_parent_id = 'e09119ea-0804-44ff-a89f-a5d60e26feb0') AS child
  RIGHT JOIN (SELECT * FROM flat_account_view WHERE ultimate_parent_id = 'e09119ea-0804-44ff-a89f-a5d60e26feb0') AS parent
  on parent.id = child.parent_id
  ;

update accounts set parent_id = '31089971-2d00-4709-8f95-aba5a8ee8d9b' where id = '492c3e5c-a57c-4710-a375-8766061552e8';


Find me in /home/meleneth/Documents/devblog/collections/_posts/2023-11-04-chimera-accountdb-hierarchy.markdown

[example link](http://example.org)

Jekyll also offers powerful support for code snippets:

{% highlight ruby %}
def print_hi(name)
  puts "Hi, Chimera AccountDB Hierarchy"
end
print_hi('Tom')
#=> prints 'Hi, Tom' to STDOUT.
{% endhighlight %}

and graphviz visualizations:

{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
Kafka      -> "Service Mesh"
GraphQL    -> "Service Mesh"
WebServer1 -> "Service Mesh"
WebServer2 -> "Service Mesh"
WebServer3 -> "Service Mesh"
}
{% endgraphviz %}
