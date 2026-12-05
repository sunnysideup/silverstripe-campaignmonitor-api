# Silverstripe campaignmonitor-api module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-campaignmonitor-api.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-campaignmonitor-api)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-campaignmonitor-api/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-campaignmonitor-api/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-campaignmonitor-api/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-campaignmonitor-api?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/campaignmonitor-api/version)](https://packagist.org/packages/sunnysideup/campaignmonitor-api)
[![License](https://poser.pugx.org/sunnysideup/campaignmonitor-api/license)](https://packagist.org/packages/sunnysideup/campaignmonitor-api)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/campaignmonitor-api/d/monthly)](https://packagist.org/packages/sunnysideup/campaignmonitor-api)


## TL;DR

Here is a simple example of how to use this API.

```php

    //...

    function subscribeToAllLists($email, $name)
    {
        $lists = Injector::inst()->get(MyCampaignMonitor::class)->getLists();
        foreach($lists as $list) {
            Injector::inst()->get(MyCampaignMonitor::class)
                ->addSubscriber($email, $name, $list)
        }
    }

    //...

```

```php


namespace MyCompany\MyWebsite\Api;

use Sunnysideup\CampaignMonitorApi\Api\CampaignMonitorAPIConnectorBase;

class MyCampaignMonitor extends CampaignMonitorAPIConnectorBase
{

    /**
     * Gets all subscriber lists the current client has created.
     *
     * @return mixed A successful response will be an object of the form
     *               array(
     *               {
     *               'ListID' => The id of the list
     *               'Name' => The name of the list
     *               }
     *               )
     */
    public function getLists()
    {
        //require_once '../../csrest_clients.php';
        require_once BASE_PATH . '/vendor/campaignmonitor/createsend-php/csrest_clients.php';
        $client_id = Environment::getEnv('SS_CAMPAIGNMONITOR_CLIENT_ID');
        if(! $client_id) {
            $client_id = $this->Config()->get('client_id');
        }

        $wrap = new \CS_REST_Clients($this->Config()->get($client_id), $this->getAuth());
        $result = $wrap->get_lists();

        return $this->returnResult(
            $result,
            'GET /api/v3.1/clients/{id}/lists',
            'Got Lists'
        );
    }

    public function addSubscriber(
        string $email,
        string $name,
        string $listID
    ) {
        //require_once '../../csrest_subscribers.php';
        require_once BASE_PATH . '/vendor/campaignmonitor/createsend-php/csrest_subscribers.php';
        $wrap = new \CS_REST_Subscribers($listID, $this->getAuth());
        $customFields = $this->cleanCustomFields([]);
        $request = [
            'EmailAddress' => $email,
            'Name' => $name,
            'CustomFields' => [],
            'Resubscribe' => true,
            'RestartSubscriptionBasedAutoResponders' => true,
            'ConsentToTrack' => 'Unchanged',
        ];
        $result = $wrap->add(
            $request
        );

        return $this->returnResult(
            $result,
            'POST /api/v3.1/subscribers/{list id}.{format}',
            'Subscribed with code ...'
        );
    }
}



```


### more examples:

please visit: https://github.com/sunnysideup/silverstripe-campaignmonitor/tree/master/src/Api/Traits

### Outstanding issues (Silverstripe 6 review)

- composer.json: suggested `campaignmonitor/campaignmonitor` not found on Packagist / no SS6 version; left in `suggest` (minor, optional).


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/campaignmonitor-api
```

### Configuration



In the `_config` folder you will find the `campaignmonitor-api.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `campaignmonitor-api.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
