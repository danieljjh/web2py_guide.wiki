## Inner join
`rows = db(db.person.id == db.thing.owner_id).select()`
`rows = db(db.person).select(join=db.thing.on(db.person.id == db.thing.owner_id))`

## Left join 
`rows = db().select(db.person.ALL, db.thing.ALL, left=db.thing.on(db.person.id == db.thing.owner_id))`
