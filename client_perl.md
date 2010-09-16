# Perl client

perl client is located in `mod/silverbox/client/perl`

1. new
```perl
     my $box = MR::SilverBox->new({
            namespaces => [ {
                indexes => [ {
                    index_name   => 'primary_id',
                    keys         => [0],
                }, {
                    index_name   => 'primary_email',
                    keys         => [1],
                }, ],
                namespace     => 0,
                format        => 'l& SSLL',
                default_index => 'primary_id',
            } ],
        },
        servers      => $server})
```

2. Insert
```perl
    $box->Insert(@tuple);
```
  Keys are implicit.

3. Select
```perl
    [\%tuple1, \%tuple2, ...] = $box->Select(@id);
    \%tuple = $box->Select($id);
    [\@tuple1, \@tuple2, ...] = $box->Select(@id, {raw => 1});
    \@tuple = $box->Select($id, {raw => 1});
    $box->Select($email, {use_index => 1});
```
  all methods bellow accept parameters in last arg just like `Select` does

4. Update
```perl
    $key = 1; # key, ID of user by default
    $field_num = 2; # posititon in tuple, starts from 0, must be >= 1
    $value = pack('L', 123);  # integer values must be packed
    $box->Update($key, $field_num, $value);
```

5. Delete
```perl
    $box->Delete($key);
```

6. AndXorAdd
  tuple elem at `$field_num` postition is subject
  of the following transform `$value = (($value & $and_mask) ^ $xor_mask) + $add_value;`
```perl
    $box->AndXorAdd($key, $field_num, $and_mask, $xor_mask, $add_value);
```

7. Bit
  perform bit op on tuple elem at `$field_num` postition, unused operands may be ommited
```perl
     $box->Bit($key, $field_num, bit_clear => $clear_mask, bit_set => $set_mask, set => $set_value);
     $box->Bit($key, $field_num, bit_set => $set_mask);
```
  note: `set` will change whole value and has higher precendence than `bit_set` and `bit_clear`

8. Num
  perfrom numeric op on tuple elem at `$field_num` postition, unused operarnd may be ommited
```perl
     $box->Num($key, $field_num, set => $set_value, num_add => $add_value, num_sub => $sub_value);
```
  note: `set` will change whole value and has higher precendence than `num_add` and `num_sub`

9. Flag
  set or clear flags on tuple, call convention is much same as for `->Bit`
```perl
    $box->Flags(bit_set => $set_mask, bit_clear => $clear_mask);
```
