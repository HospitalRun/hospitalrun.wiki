## inventory
Items owned and stored by the clinic/hospital.
### interactions on the inventory module
* list items
* create item
* delete item
* make a request -> request for moving an item from one location to another. The locations can also be in different hospitals/clincs. The arrival location could be missing: for example medicines given to a patient.
* incoming items (goods-received) -> items that have arrived and inside the same invoice. It is possible to insert to the inventory, line by line, all the items that have arrived.
### inventory item object
* id
* name
* rank
* cross reference
* type
* quantity
* unit: unit of measure, for example box.
* sale price per unit
* reorder point -> when the stock is below this point, it will be automatically reordered/notified to order
* log of purchase objects: see below
* location
* barcode
* transaction log
### purchase object
* date Received	
* invoice Number
* original Quantity
* unit
* purchase Cost
* gift in Kind
* serial/Lot Number	
* expiration Date
* vendor
* vendor item number
* location
* aisle location
### location adjustment
* item
* start location
* adjustment type
* quantity
* reason
* date
* expense to
### transaction object
These object are created during a fullfilment of a request.
* date completed
* quantity
* transaction type
* expense to
## patients
## scheduling
## imaging
## medication
## labs
## billing
## incident
## adminstration
