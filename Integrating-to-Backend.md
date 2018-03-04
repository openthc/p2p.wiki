Implementing the peer-to-peer node for your company is a fairly straight forward process.  Simply connect controllers for those object-lookup paths you want to respond to.

## Objects

### Lot

Very simple, connect to your DB, inflate the lot record, map to output json, done.

### QA

Very simple, connect to your DB, inflate the QA record, perhaps searching up-the-inventory history chain to find the proper QA results.  Only return one QA Result object, map to output json, done.

### Product

Details about the packages, a simple lookup to what is called an "Inventory Type" in LeafData.  Only a few attributes matter.

### Strain

Very simple.

## Implementation 

On my local installation I created a new top-level directory with my company name (./Edoceo) and then I copied the Example handlers there.  They were edited to use my DB lookup and map and return one object.

I had to edit the front-controller (./webroot/front.php) to then use these classes in place of the Example ones.

`$this->get('/lot/{license}/{guid}', 'Edoceo\Lot')`

