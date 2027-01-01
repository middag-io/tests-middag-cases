# Test cases

What a web framework has to do, written as cases: a situation and the answer that is expected. They are data, in JSON, with no program, so a library in any language can prove itself against the same ones.

An everyday example. A person tries to open the contract of another customer. The answer has to be the same as for a contract that does not exist. Here this is a case, and a library complies when it gives that answer.

## Install

```sh
composer require --dev middag-io/test-cases
```

```sh
npm install --save-dev @middag-io/test-cases
```

The files are in `cases/`, one for each set. `schema.json` describes their format.

In Node, import a file as `@middag-io/test-cases/cases/cache-cases.json`, with `{ type: 'json' }`.

## The sets

| Set | Cases | What it is about |
| --- | --- | --- |
| [`access`](cases/access-cases.json) | 20 | What enters by an address |
| [`cache`](cases/cache-cases.json) | 29 | A copy of a value, kept for a time in front of its source |
| [`call`](cases/call-cases.json) | 34 | A request that our code sends to another system |
| [`console`](cases/console-cases.json) | 7 | Commands that a person or a machine runs |
| [`customer`](cases/customer-cases.json) | 4 | The rows of one customer never reach another |
| [`database`](cases/database-cases.json) | 20 | Changes of the structure of a database, and writes inside a transaction |
| [`database-rows`](cases/database-rows-cases.json) | 5 | Lists, pages, sums and searches of rows |
| [`files`](cases/files-cases.json) | 17 | Files that somebody sends, keeps and downloads |
| [`forms`](cases/forms-cases.json) | 20 | What a page sends, where everything is text |
| [`grants`](cases/grants-cases.json) | 1 | What each role allows |
| [`injection`](cases/injection-cases.json) | 8 | How the parts of an application receive what they need |
| [`integration`](cases/integration-cases.json) | 1 | What our interface answers to another system |
| [`internal-events`](cases/internal-events-cases.json) | 6 | An operation saves a record and tells the other parts |
| [`language`](cases/language-cases.json) | 9 | The texts of a product in more than one language |
| [`line`](cases/line-cases.json) | 1 | The wait before the next try of a work that failed |
| [`log`](cases/log-cases.json) | 20 | Each step writes one line |
| [`mail`](cases/mail-cases.json) | 5 | One message, given to a mail server |
| [`modules`](cases/modules-cases.json) | 7 | The modules of an application, and what each one needs |
| [`notice`](cases/notice-cases.json) | 10 | Signed notices |
| [`notification`](cases/notification-cases.json) | 3 | Messages to a person, in and out of production |
| [`password-hashing`](cases/password-hashing-cases.json) | 8 | How a password is kept and checked |
| [`personal-data`](cases/personal-data-cases.json) | 8 | The data of one person |
| [`queue`](cases/queue-cases.json) | 5 | Work that was lost with its worker |
| [`rate-limit`](cases/rate-limit-cases.json) | 2 | How many requests one address may make in a period |
| [`schedule`](cases/schedule-cases.json) | 13 | Work that starts by the clock |
| [`screens`](cases/screens-cases.json) | 8 | A page that the server describes and the browser draws |
| [`signal`](cases/signal-cases.json) | 8 | The id that follows a request, and the errors that are reported |
| [`start`](cases/start-cases.json) | 15 | The start of an application |
| [`telemetry`](cases/telemetry-cases.json) | 3 | What an application says about itself |
| [`user-interface`](cases/user-interface-cases.json) | 4 | What a browser shows and opens |
| [`validation`](cases/validation-cases.json) | 16 | Each case reads one input against a schema of 'world' |
| [`version-skew`](cases/version-skew-cases.json) | 1 | A page that was built before the server changed |

## How a case is read

```json
{
  "format": 1,
  "about": "What the set is about, and what its own words mean.",
  "world": {},
  "cases": [
    {
      "name": "a01 a visitor uses only what is public",
      "steps": [
        { "op": "request", "method": "GET", "path": "/health", "expect": { "status": 200 } }
      ]
    }
  ]
}
```

1. The first word of `name` is the code of the case. It does not change.
2. Every case starts from nothing, or from what the file says beside `cases`. Two cases share nothing.
3. The steps run in order. `op` is the operation, and the other fields are what it receives.
4. `expect` has only the fields that matter. A field of your answer that is not there is free.

## How to use it

You write one adapter for each set: a class with one method for each `op`, which calls your library and answers with the fields of `expect`. The program that reads the file is small:

```php
$folder = Composer\InstalledVersions::getInstallPath('middag-io/test-cases') . '/cases';
$suite = json_decode(file_get_contents("$folder/cache-cases.json"), true, 512, JSON_THROW_ON_ERROR);

foreach ($suite['cases'] as $case) {
    $adapter = new CacheAdapter($suite, $case);
    foreach ($case['steps'] as $step) {
        $answer = $adapter->{$step['op']}($step) ?? [];
        foreach ($step['expect'] ?? [] as $field => $wanted) {
            assert(($answer[$field] ?? null) === $wanted, $case['name']);
        }
    }
}
```

**Break your library on purpose once for each set.** If no case notices, the adapter is answering by itself, and not your library.

A case that your library does not meet yet goes to a list of your own, with the reason. When it starts to pass, take it out of the list.

## Versions

| Change | Version |
| --- | --- |
| Another answer is expected, a case leaves, or the format changes | MAJOR |
| A new case, or a new set | MINOR |
| A text that changes no answer | PATCH |

Before 1.0.0 the cases still change, and what would be a MAJOR is a MINOR.

## Take part

The files are generated, so a change made here would be lost. If a case looks wrong, or one is missing, open an issue with the situation and the answer that you expect.

## Licence

[Apache-2.0](LICENSE)
