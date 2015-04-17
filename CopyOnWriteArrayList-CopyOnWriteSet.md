    copyOnWrite是读写分离的容器

    add remove等操作是有并发控制的,而读操作是没有并发控制的,可以保证读的高并发

>     transient final ReentrantLock lock = new ReentrantLock();
>     final Object[] getArray() {
>         return array;
>     }
>     public E get(int index) {
>         return get(getArray(), index);
>     }

>     /**
>      * Replaces the element at the specified position in this list with the
>      * specified element.
>      *
>      * @throws IndexOutOfBoundsException {@inheritDoc}
>      */
>     public E set(int index, E element) {
>         final ReentrantLock lock = this.lock;
>         lock.lock();
>         try {
>             Object[] elements = getArray();
>             E oldValue = get(elements, index);

>             if (oldValue != element) {
>                 int len = elements.length;
>                 Object[] newElements = Arrays.copyOf(elements, len);
>                 newElements[index] = element;
>                 setArray(newElements);
>             } else {
>                 // Not quite a no-op; ensures volatile write semantics
>                 setArray(elements);
>             }
>             return oldValue;
>         } finally {
>             lock.unlock();
>         }
>      }