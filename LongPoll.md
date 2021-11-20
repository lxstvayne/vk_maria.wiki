Экземпляр класса `LongPoll` позволяет обрабатывает события в сообществе. Он предоставляет обработку как через цикл:
```python
vk = Vk(access_token='blablabla')
lp = LongPoll(vk)
```
```python
for event in lp.listen():
    ...
```
Так и через удобный декоратор `event_handler`:
```python
@lp.event_handler(event_type=EventType.MESSAGE_NEW)
def do_smth(event):
    ...

lp.polling()
```