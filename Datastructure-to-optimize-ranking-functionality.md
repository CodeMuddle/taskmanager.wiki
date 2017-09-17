//1,2,3,4 :: type
// using doubly linked list
// Functions will be reconstructed as prototype functions for optimization
// Write code for importing from last data Structure
// Check if callback is a function



var object = {
    contents:{},
    _head:null,
    _tail:null,
    _type:null,
    init:function(type, _import) {
        
    },
    _import:function(list){

    },
    forEach:function(callBack) {
        
    },
    _next:function(current) {
		if('next' in current && current.next){
            return this.get(current.next);
        }
        return null;
    },
    get: function(id) {
		return this.contents[id] || null;
    },
    _getHead:function() {
        return this._head ? this.get(this._head) : null;
    },
    addAfter:function(content,afterId) {
        var current = this.get(afterId);
        var currentNext = current.next && this.get(current.next) || null;
        current.next = content.id;
        content.prev = current.id;
        if(currentNext) {
           currentNext.prev = content.id;
           content.next = currentNext.id;
        } else {
           content.next = null;
           this._tail = content.id;
        }
    },
    add:function(content) {
        if(this._tail) {
        	var tail = this.get(this._tail);
        	content.prev = this._tail;
            tail.next = content.id;
        }
        this._tail = content.id;

        if(!this._head) {
            this._head = content.id;
        }
        
    },
    remove:function() {

    },
    _destroy:function() {

    }
};