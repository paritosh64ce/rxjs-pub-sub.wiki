## How to use

1. Install the module.

    ```console
    npm i @pscoped/ngx-pub-sub --save
    ```

    > I had to scope ( `@pscoped` ) my package with something, because another package having similar name was already published for AngularJS (v 1.x)

2. Import `NgxPubSub` module into your module

    ```typescript
    import { NgxPubSubModule } from '@pscoped/ngx-pub-sub';

    @NgModule({
        ....
        imports: [
            .....
            NgxPubSubModule
        ],
        ....
    })
    export class AppModule {}
    ```

3. Register the events if you'd like to support events with last or historical values.

    ```typescript
    export class AppComponent {
        latestEvent = 'randomLast';
        historicalEvent = 'randomHistory';

        constructor(pubsubSvc: NgxPubSubService) {
            pubsubSvc.registerEventWithHistory(this.historicalEvent, 6);
            pubsubSvc.registerEventWithLastValue(this.latestEvent, undefined);
        }
    }
    ```

4. Use `NgxPubSubService` and subscribe to your event.

    ```typescript
    export class SubscriberComponent implements OnDestroy {
        
        subscription1: Subscription;
        subscription2: Subscription;
        subscription3: Subscription;
        myNumber1: number;
        myNumber2: number;
        myNumber3: number;

        constructor(private pubSub: NgxPubSubService) { }

        ngOnInit() {
            this.subscription1 = this.pubSub.subscribe('randomNormal',
                                    data => this.myNumber1 = data);
            this.subscription2 = this.pubSub.subscribe('randomHistory',
                                    data => this.myNumber2 = data);
            this.subscription3 = this.pubSub.subscribe('randomLast',
                                    data => this.myNumber3 = data);
        }

        ngOnDestroy() {
            this.subscription1.unsubscribe();
            this.subscription2.unsubscribe();
            this.subscription3.unsubscribe();
        }
    }
    ```

5. And publish the event.

    ```typescript
    export class PublisherComponent {

        normalEvent = 'randomNormal';
        historicalEvent = 'randomHistory';
        latestEvent = 'randomLast';

        random: number;
        constructor(private pubsub: NgxPubSubService) { }

        publish() {
            this.random = Math.floor(Math.random() * 100);

            this.pubsub.publishEvent(this.normalEvent, this.random);
            this.pubsub.publishWithHistory(this.historicalEvent, this.random);
            this.pubsub.publishWithLast(this.latestEvent, this.random);
        }
    }
    ```

## Ground Rules

> Note: Here normal event means event's data will be vanished if no subscriber is there at the time of publishing the event. Historical values or last value will not be provided to the subscribers for such events.

1. An event has to be registered if last value or historical values have to be supported.
2. Once event name is registered for a type (to support either normal, last value support or historical value support), the same name cannot be used to publish/subscribe for another type unless it is completed by someone.
3. Normal events need not to be registered. If event is not found at the time of publishing or subscribing, the same will be registered as a normal event.
4. You can register the events anywhere in your code, however, we recommand to have it at one place only,
i.e. inside the root component of your application, like what you see in [app.component.ts](https://github.com/paritosh64ce/ngx-pub-sub/blob/master/apps/test-app/src/app/app.component.ts)

If an event having name 'randomHistory' is registered to support historical values, the same event name cannot be used to register or publish event with other type (i.e. last value support or normal event) unless it is completed programmatically.

## Developing and Contributing
> The repository also comes with the demo application. Check the Github repo link.
