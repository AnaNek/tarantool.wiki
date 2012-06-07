# What’s wrong with the old UPDATE?

The current UPDATE command implementation has a few logical defects. The old algorithm recalculates tuple indexes at the  last moment, and thus it can’t operate with inserted fields in the same command which inserts them, and when a command is split in two or more commands, the end result may be different. Some operation sequences, such as ``push_back(insert(-1))`` ``pop_back(delete(-1))`` have non-obvious behavior.

That is why we should develop a new algorithm which doesn’t have the described defect. The algorithm should satisfy the following criteria:
  - Any sequence of operations, executed either as one big command or as two or more small commands (with the save ordering) should have the same effect;
  - The algorithm should have computational complexity O(n*log(n)) or lower, where n is the number of operations in the command (we assume that n << m, where m is the number of fields in the tuple);
  - The algorithm should be optimized to minimize memory allocation.

# An alternative

## Back to the future

A simple implementation which satisfies the criteria is:
Move all tuple fields to a vector;
Apply all operation to the fields of the vector;
Write the  vector to the new tuple.
It has computational complexity O(m*m), where m -- the number of fields in the tuple. However m >> n, therefore O(m*m) > O(n*log(n)).

## The list can help

We can modify our algorithm in the following way:
Create a list which initially has only one element -- a blob with all tuple fields;
When there is an operation on field i, we iterate through the list until we find an element which "contains" the required field. If the element spans more than one field, we spit it in three: a head (all fields before the  required field), the required field and a tail (all fields after the required field).

Pseudo code:

	struct list {
		struct list *next;
		struct field *first_field;
		int field_count;
	};

	field *
	get_field_from_list(list *head, int n)
	{
		for (list *l = head; l != NULL; ++l) {
			if (l->field_count < n)
				if (l->field_count == 1)
					/* this node contains only one field, and we can return it right away */
					return l->first_field;
				else
					/* We should cut out the requested field from a blob with more than one field */
					return split_list(list *l, n);
			n -= l->field_count;
		}
		return NULL;
	}

	struct field *
	split_list(list *head, int n)
	{
		/* create list node with have only required field (fields_count == 1) */
		list *cut_node = create_list(get_field(l->first_field, n), 1);
		/* create list node with tail after required field */
		list *cut_ tail = create_list(get_field(l->first_field, n + 1), l->fields_count - n - 1);
		/* decrease fields count in head, now it have only fields before required field */
		head->fields_count = n;
		/* save pointer to tail */
		list *tail = head->next;
		/* linking cut_node and cut_tail to list */
		head->next = cut_node;
		cut_node->next = cut_tail;
		cut_tail->next = tail;

		return cut_node->first_field;
	}

Since the algorithm uses lazy node allocation, it is easy to show that the list will have fewer nodes than n + 2, therefore computable complexity of the algorithm is O(n*n).

## Cut the rope

The linear data structures like vector, list, queue, etc have linear computable complexity of search or insertion. We can try to use a tree-like data structure instead, such as 'rope'.

The rope is data structure which allow use sequencing data (like vector, list, tuple etc..) in tree representation. Indexing computable complexity of the rope is O(log(n)) (it's faster than _list_) and insert computable complexity of the rope new element in O(log(n)) time (it's faster than _vector_). The re-balancing procedure helps to keep the rope O(log(n)) depth.

	Operations	Rope		List	Vector
	index		O(log(n))	O(n)	O(1)
	split		O(log(n))	O(1)	O(n)
	concatenate	O(log(n))	O(1)	O(n)
	insert		O(log(n))	O(1)	O(n)
	delete		O(log(n))	O(1)	O(n)

The rope has two main operations _split_ and _concatenate_. Another operations like extract, insert, delete are defined via _split_ and _concatenate_.

For example, we have a rope of tuple fields:

	    r = {4: 0, 1, 'a', 'b'}

If we want to get extract field the second we should do following moves:
1. split(r, 1):

	    r1
	    └── {1: 0}
	    r2
	    └── {3: 1, 'a', 'b'}

2. split(r2, 1):

	    r1
	    └── {1: 0}
	    r2
	    └── {1: 1}
	    r3
	    └── {2: 'a', 'b'}

3. concatenate(r1, r2, r3)

	    r
	    └── {4}
	        ├── {1: 0}
	        └── {3}
	            ├── {1: 1}
	            └── {2: 'a', 'b'}

The insertion works same. Now insert 'z' in the rope before the second field. For that we should following actions:

1. split(r, 1):

	    r1
	    └── {4}
	        └── {1: 0}
	    r2
	    └── {3}
	        ├── {1: 1}
	        └── {2: 'a', 'b'}

2. concatenate(r1, rope('z'), r2):

	    r
	    └── {4}
	        ├── {2}
	        │   ├── {1: 0}
	        │   └── {1: 'z'}
	        └── {3}
	            ├── {1: 1}
	            └── {2: 'a', 'b'}

As we can see from the comparison table the algorithm can become faster if we replace list with rope.

	struct rope {
		rope *left;
		rope *right;
		int weight;
		field *field_list;
	};

	field *
	get_field_from_rope(rope *root, int n)
	{
		rope *r = find_rope_node(root, n);
		if (r->weight == 1)
			return r->field_list;
		/* The node constans mode than one field. Split it’s on tree parts and concat it. */
		rope cut_node = split_rope(root, n - 1);
		rope cut_tail = split_rope(cut_node, 1);
		concat_rope(root, cut_node);
		concat_rope(root, cut_tail);

		return cut_node->fields_list;
	}

	rope *
	find_rope_node(rope *r, int n)
	{
		if (r->weight < n)
			/* the seeking field is forward to */
			return get_field_from_rope(r->right, n - r->weight);
		else
			if (r->left != NULL)
				/* it isn’t leaf, go deeper */
				return get_field_from_rope(r->right, n);
			else
				return r;
	}

As we can see now, the algorithm has O(n*log(n)) computational complexity.

For example, we have tuple ``(0, 1, 'a', 'c')`` and UPDATE command ``{ ADD 1 2, INSERT 3 'b', DELETE 4 }``

	rope
	└── {4: 0, 1, 2, 3}
	
	1. Do ADD 1 2
		a. extract field 1:
		rope
		└── {4}
		    ├── {1: 0}
		    └── {3}
			├── {1: 1}
			└── {2: 'a', 'c'}
		b. apply operation to field:
		rope
		└── {4}
		    ├── {1: 0}
		    └── {3}
		        ├── {1: 3}
		        └── {2: 'a', 'c'}
	2. Do INSERT 3 'b'
		a. insert field:
		rope
		└── {5}
		    ├── {1: 0}
		    └── {4}
		        ├── {2}
		        │   ├── {1: 3}
		        │   └── {1: 'a'}
		        └── {2}
		            ├── {1: 'b'}
		            └── {1: 'c'}
	3. Do DELETE 4
		a. delete field:
		rope
		└── {5}
		    ├── {1: 0}
		    └── {4}
		        ├── {2}
		        │   ├── {1: 3}
		        │   └── {1: 'a'}
		        └── {2}
		            └── {1: 'b'}

If we'd like to perform update operations in place, we should allocate additional buffers for intermediate results, since we can't modify the original tuple. However, if we allocate new tuple space in advance and then we do operations right in the new tuple, we can reduce additional memory allocation to few cases where it is really needed. For example, if we set field to a huge value and then, with the next operation, we reduce it to a small value, the intermediate result (after SET) can't overflow the new tuple buffer.

## The gist of the new algorithm

For memory optimization we make some changes in the algorithms. We don’t do operations in place in the rope; instead, we save the operation to the rope node. Output of the algorithm is a sorted sequence of operations which produces the same result as the input sequence.

	struct rope {
		rope *left;
		rope *right;
		int weight;
		field *field_list;
		op_list *ops;
	};

	/* insert operations to rope*/
	rope_node *root = new_rope(tuple->fields, tuple->fields_count);
	foreach (op = op_list) {
		rope_node *r = get_field_from_rope(root, op->fiend_no);
		put_to_list(op, r->ops);
	}

	/* do tree traversal from left to rigth: calc new tuple length*/
	length = 0;
	foreach (rope_node *r = root)
		length += get_node_length(r);

	/* do tree traversal from left to rigth: create and fill new tuple */
	new_tuple = create_tuple(length);
	foreach (rope_node *r = root)
		apply_ops_to_field(new_tuple, r->ops_list);