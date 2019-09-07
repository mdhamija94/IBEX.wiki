# Database Schema

## `users`

<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>session_token</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `sneakers`

<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>description</td>
    <td>text</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>sku</td>
    <td>string</td> 
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>release_date</td>
    <td>date</td> 
    <td>not null, default: "-"</td>
  </tr>
  <tr>
    <td>colorway</td>
    <td>string</td> 
    <td>not null, default: "-"</td>
  </tr>
  <tr>
    <td>brand</td>
    <td>string</td> 
    <td>not null, default: "-", indexed</td>
  </tr>
  <tr>
    <td>silhouette</td>
    <td>string</td> 
    <td>not null, default: "-", indexed</td>
  </tr>
  <tr>
    <td>technology</td>
    <td>string</td> 
    <td>not null, default: "-", indexed</td>
  </tr>
  <tr>
    <td>designer</td>
    <td>string</td> 
    <td>not null, default: "-", indexed</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on `name, unique: true`
* index on `sku, unique: true`
* index on `brand, silhouette, technology, designer`

## `listings`

<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>sneaker_id</td>
    <td>integer</td> 
    <td>not null, indexed</td>
  </tr>
  <tr>
    <td>size</td>
    <td>float</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>price</td>
    <td>integer</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>condition</td>
    <td>string</td> 
    <td>default: "New"</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* index on `sneaker_id`

## `shopping_cart`

<table>
  <tr>
    <th>column name</th>
    <th>data type</th> 
    <th>details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td> 
    <td>not null, primary key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td> 
    <td>not null, indexed, scoped unique</td>
  </tr>
  <tr>
    <td>listing_id</td>
    <td>integer</td> 
    <td>not null, indexed, scoped unique</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td> 
    <td>not null</td>
  </tr>
</table>

* `user_id` references `users`
* `listing_id` references `sneakers`
* index on `:user_id`
* index on `:listing_id`
* index on `[:user_id, :listing_id], unique: true`