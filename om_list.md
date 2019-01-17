# om::list\<T\>

## Overview:

om::list\<T\> implements a doubly linked list of objects of type T. This implementation shares almost the same API as it is known from std::list\<T\>. It provides only the random `iterator`, which should be sufficient for most Arduino projects. It provides special features as splice, find, find_if, remove, remove_if, sort. Some of them do even take lambda expressions to complete the task.  

The following struct and method is used in the following list-operations:
```
struct Player
{
   char m_name[8+1];
   int m_val1;
   int m_val2;
   int m_val3;

   Player(const char* name, int val1, int val2, int val3)
         : m_val1(val1)
         , m_val2(val2)
         , m_val3(val3)
   {
     strncpy(m_name, name, 8);
     m_name[8] = '\0';
   }

   bool operator< (const Player &rhs)
   {
     return strncmp(m_name, rhs.m_name, 8) < 0;
   }

   int sum() const
   {
     return m_val1 + m_val2 + m_val3;
   }
};

bool compareSumV123(const Player&a, const Player&b)
{
   return a.sum() < b.sum();
}
```

```
om::list<Player>   someData;
someData.push_back(Player("Alpha",  1, 2, 3));
someData.push_back(Player("Bravo",  4, 5, 6));
someData.push_back(Player("Charly", 7, 8, 9));
someData.push_back(Player("Delta", 10, 0, 20));

om::list<Player>   moreData;
moreData.push_front(Player("Echo",  1, 2, 3));
moreData.push_back(Player("Foxtrott",  4, 5, 6));
moreData.push_front(Player("Golf", 7, 8, 9));
moreData.push_back(Player("Hotel", 10, 0, -20));
moreData.push_front(Player("India", 30,40, -50));

auto it = someData.begin();
it += 2;      // pointing to "Charly", iterator arithmetics

// move all elements from moreData into someData, insert before element referend by it
someData.splice(it, moreData);
someData.sort(); // using Player::operator<, would fail at compile time if no matching operator< found

// find and move "Golf" back to moreData, use lambda-expression as search criteria 
// (yes, it compiles and works on Arduino UNO, too!)
const char* suche = "Golf";
it = someData.find_if( [&](const Player &ds){   
   return strncmp(suche, ds.m_name, 8) == 0; 
});
if (it != someData.end())
   moreData.splice(moreData.end(), someData, it);

Serial.println("Scanning through list<Player>, sorted by operator<, where is 'Golf'?");
Serial.println(someData.size());
for(auto it = someData.begin(); it != someData.end(); ++it)
{
   Serial.println(it->m_name);
   Serial.print(it->m_val1);   Serial.print(", ");
   Serial.print(it->m_val2);   Serial.print(", ");
   Serial.println(it->m_val3);
}

// using an explicit function
someData.sort( compareSumV123 );

// same but using a lambda:
someData.sort( [](const Player &a, const Player &b){
   return a.sum() < b.sum();
});

Serial.println("Scanning through list<Player>, sorted by compareSumV123");
Serial.println(someData.size());
for(auto it = someData.begin(); it != someData.end(); ++it)
{
   Serial.println(it->m_name);
   Serial.print(it->m_val1);   Serial.print(" + ");
   Serial.print(it->m_val2);   Serial.print(" + ");
   Serial.print(it->m_val3);   Serial.print(" = ");
   Serial.println(it->sum());
}
```

## Methods om::list\<T\>:

### Constructors, Destructors
* `list();`<br/>
* `list(const list<T> &other);`<br/>
* `list(list<T> &&other);`<br/>
* `~list();`<br/>

### Sizing
* `uint32_t size() const;`<br/>
* `void resize(uint32_t count);`<br/>
* `void resize(uint32_t count, const T& value);`<br/>
* `bool empty() const;`<br/>

### Front, Back elements
* `T& front();`<br/>
* `T& back();`<br/>

### Pushing, Inserting, Splicing
* `void push_front(const T &e);`<br/>
* `void push_front(T &&e);`<br/>
* `void push_back(const T &e);`<br/>
* `void push_back(T &&e);`<br/>
* `iterator insert(iterator pos, const T &e);`<br/>
* `void insert(iterator pos, uint32_t count, const T &e);`<br/>
* `void splice(iterator pos, list<T> &other);`<br/>
* `void splice(iterator pos, list<T> &other, iterator it);`<br/>
* `void splice(iterator pos, list<T> &other, iterator first, iterator last);`<br/>

### Popping, Erasing, Removing
* `void pop_front();`<br/>
* `void pop_back();`<br/>
* `void erase(iterator pos);`<br/>
* `void erase(iterator first, iterator last);`<br/>
* `void remove(const T& data);`<br/>
* `template <typename F> void remove_if( F test );`<br/>
* `void clear();`<br/>

### Algorithms
* `void sort();`<br/>
* `template<typename F> void sort( F comp );`<br/>
* `iterator find(const T& data) const;`<br/>
* `template <typename F> iterator find_if( F test ) const;`<br/>

### Iterators
* `iterator begin();`<br/>
* `iterator end();`<br/>

## Methods om::list\<T>\::iterator:

### Constructors, Destructors
* `iterator();`<br/>

### Element access
* `T &operator*() const;`<br/>
* `T *operator->() const;`<br/>

### Comparison
* `bool operator != (const iterator &rhs) const;`<br/>
* `bool operator == (const iterator &rhs) const;`<br/>

### Iterator arithmetics
* `iterator& operator++(int);`<br/>
* `iterator operator++();`<br/>
* `iterator& operator--(int);`<br/>
* `iterator operator--();`<br/>
* `iterator& operator += (unsigned int count);`<br/>
* `iterator& operator -= (unsigned int count);`<br/>
* `iterator operator+(unsigned int count) const;`<br/>
* `iterator operator-(unsigned int count) const;`<br/>
