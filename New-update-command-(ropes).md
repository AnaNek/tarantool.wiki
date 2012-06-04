# What’s wrong with the old UPDATE?

The current UPDATE command implementation has few logical defect. The old algorithm recalculates tuple indexes at last moment, that’s why we can’t operate with inserted fields in the same command and we can’t split command on few command. Also, some command, like ``push_back(insert(-1))`` ``pop_back(delete(-1))`` have unobvious behaviour.

That is why we should develop new algorithm which doesn’t have described defect. The algorithm should satisfy following criterions:
  - Any operation sequence which is executed as one big command or two or more small commands (with save ordering) should be equal;
  - The algorithm should has approximately computable complexity O(n*log(n)) on lower where n is number of operations in the command (we assume that the m >> n, where m is number of field the tuple);
  - The algorithm should optimized by memory allocation.

# An alternative

## Back to the future

As simplest solution which is satisfying the condition is following algorithm:
Move all tuples field to vector;
Apply all operation to the fields vector;
Write vector to new tuple.
It has computable complexity O(m*m), where m -- number of fields in the tuple. However m >> n, therefore O(m*m) > O(n*log(n)).

## The list can help

We can modify our algorithm in the following way:
Create a list which have one element -- blob of all tuple’s fields;
When we should operate with field i, we iterate in the list until we find node which have required field. If the node have more than one field, we should spit it on three node: head (all fields before required field), required field and tail (all fields after required).

Pseudo code looks like this:

	struct list {
		struct list *next;
		field *first_field;
		int fields_count;
	};

	field *
	get_field_from_list(list *head, int n)
	{
		for (list *l = head; l != NULL; ++l) {
			if (l->fields_count < n)
				if (l->fields_count == 1)
					/* this node contains only one fields, and we can return it right now */
					return l->first_field;
				else
					/* We should cut required field from fields blob */
					return split_list(list *l, n);
			n -= l->fields_count;
		}

		return NULL;
	}

	field *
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

Since the algorithm uses lazy node allocation, that easy to show what the list will be have nodes less or equal than n + 2, therefore computable complexity of the algorithm is O(n*n).

## Cut the rope

The linear data structures like vector, list, queue, etc have linear computable complexity of indexation or insertion. We can try to use tree-like data structures like rope.

	Operations	Rope		List	Vector
	index		O(log(n))	O(n)	O(1)
	split		O(log(n))	O(1)	O(n)
	concatenate	O(log(n))	O(1)	O(n)
	insert		O(log(n))	O(1)	O(n)
	delete		O(log(n))	O(1)	O(n)


As we can see from compare table the algorithm can be optimized if we replace list to rope.

	struct rope {
		rope *left;
		rope *right;
		int weight;
		field *fields_list;
	};

	field *
	get_field_from_rope(rope *root, int n)
	{
		rope *r = find_rope_node(root, n);
		if (r->weight == 1)
			return r->fields_list;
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

As we can see. now the algorithm has O(n*log(n)) computable complexity.

If we will do operations inplace, we should allocate additional buffers for keeping intermediate results, becouse we can't modify oroginal tuple. However, if we will allocate new tuple space before and then we will do operations rigth in new tuple, we can reduce additional memory allocation to few cases where it realy need. For example if we set fied to huge value than we reduce it to small value by splice, the intermediate result (after set) can't be placed to new tuple (no such space).

## Pinch of current algorithm

For memory optimization we make some changes in the algorithms. We don’t do operations in place in the rope; instead of we save the operation to the rope node. Output of algorithm is sorting sequence of operations which equal base sequence.

	/* insert operations to rope*/
	rope_node *root = new_rope();
	foreach (op = op_list) {
		rope_node *node = get_field_from_rope(root, op->fiend_no);
		put_operation_to_node(op);
	}

	/* do tree traversal from left to rigth: calc new tuple length*/
	length = 0;
	foreach (rope_node *r = root)
		length += get_node_length(r);

	/* do tree traversal from left to rigth: create and fill new tuple */
	new_tuple = create_tuple(length);
	foreach (rope_node *r = root)
		apply_ops_to_field(new_tuple, r->ops_list);