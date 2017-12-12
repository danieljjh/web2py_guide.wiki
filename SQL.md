## Inner join
`rows = db(db.person.id == db.thing.owner_id).select()`

或者

`rows = db(db.person).select(join=db.thing.on(db.person.id == db.thing.owner_id))`


## Left join 
`rows = db().select(db.person.ALL, db.thing.ALL, left=db.thing.on(db.person.id == db.thing.owner_id))`

`product_dtl = db(
		                 (db.products.id == product_id) 
		                 & (db.products.category_id == db.category.id)
		                 ).select(
		                 db.products.ALL, db.category.ALL, db.product_pic.ALL,left = db.product_pic.on((db.product_pic.product_id == product_id))`

