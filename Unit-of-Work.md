# Unit of Work

Unit of Work is quite important part. If you work with some data, you want to keep it consistent. Because of that there are Transactions. In ORM/ODM world it's not enought. For example, you have instance of Employee. You create transaction, change employee's name and something happen, some error has been throwed. You'll rollback changes in DB but this change is still in instance on given employee and you can't do anything.

## Examples

```javascript
// imports...
// let teacher = ....

// You want to create  students, let's say one depends on the other for any reason..
let s1 = new Student({
	name: "Student no. 1",
	teacherId: teacher.id
});

let s2 = new Student({
	name: "Student no. 2",
	teacherId: teacher.id
});

await $um.UnitOfWork.create(async (uow) => {
	uow.insert(s1); // insert first student

	// This logic can be in different method eg.
	await uow.nest(async (uow) => {
		uow.insert(s2); // insert second student
		await uow.saveChanges();
	});

	// Do something else... but,.. what?
	throw new Error("Something hapenned here");

	await uow.saveChanges();
});
```

