# XSOAR Unit Test Patterns Reference

## Test File Structure

```python
"""Unit tests for <IntegrationName>."""

import json
import os
import pytest

import demistomock as demisto
from CommonServerPython import *

# Import the module under test
from <IntegrationName> import (
    Client,
    command_one_command,
    command_two_command,
    test_module,
)


''' HELPER FUNCTIONS '''


def util_load_json(path: str) -> dict:
    """Load a JSON file from test_data directory."""
    with open(path, encoding='utf-8') as f:
        return json.load(f)


''' FIXTURES '''


@pytest.fixture
def client():
    """Create a test client."""
    return Client(
        base_url='https://test.example.com/api',
        verify=False,
        proxy=False,
        headers={'Authorization': 'Bearer test-key'}
    )


''' TESTS '''


class TestTestModule:
    """Tests for the test-module command."""

    def test_test_module_success(self, requests_mock, client):
        """Test successful connectivity check."""
        requests_mock.get(
            'https://test.example.com/api/health',
            json={'status': 'healthy'}
        )
        result = test_module(client)
        assert result == 'ok'

    def test_test_module_auth_failure(self, requests_mock, client):
        """Test authentication failure handling."""
        requests_mock.get(
            'https://test.example.com/api/health',
            status_code=401
        )
        with pytest.raises(DemistoException):
            test_module(client)


class TestCommandOne:
    """Tests for command-one command."""

    def test_command_one_success(self, requests_mock, client):
        """
        Given:
            - Valid arguments with param='test_value'
        When:
            - Running command_one_command
        Then:
            - Returns CommandResults with expected outputs
        """
        mock_response = util_load_json('test_data/command_one_response.json')
        requests_mock.get(
            'https://test.example.com/api/endpoint/test_value',
            json=mock_response
        )

        args = {'param': 'test_value'}
        result = command_one_command(client, args)

        assert isinstance(result, CommandResults)
        assert result.outputs_prefix == 'Integration.Object'
        assert result.outputs_key_field == 'id'
        assert len(result.outputs) > 0

    def test_command_one_empty_results(self, requests_mock, client):
        """
        Given:
            - Arguments that return empty results
        When:
            - Running command_one_command
        Then:
            - Returns CommandResults with empty outputs
        """
        requests_mock.get(
            'https://test.example.com/api/endpoint/empty',
            json=[]
        )

        args = {'param': 'empty'}
        result = command_one_command(client, args)

        assert isinstance(result, CommandResults)
        assert result.outputs == []

    def test_command_one_missing_required_arg(self, client):
        """
        Given:
            - Missing required argument
        When:
            - Running command_one_command
        Then:
            - Raises appropriate error
        """
        args = {}
        with pytest.raises((ValueError, DemistoException)):
            command_one_command(client, args)


class TestCommandTwo:
    """Tests for command-two command."""

    def test_command_two_with_limit(self, requests_mock, client):
        """
        Given:
            - A limit argument of 5
        When:
            - Running command_two_command
        Then:
            - Returns at most 5 results
        """
        mock_response = util_load_json('test_data/command_two_response.json')
        requests_mock.get(
            'https://test.example.com/api/items',
            json=mock_response
        )

        args = {'limit': '5'}
        result = command_two_command(client, args)

        assert isinstance(result, CommandResults)
        assert len(result.outputs) <= 5


''' HELPER FUNCTION TESTS '''


class TestHelpers:
    """Tests for helper/utility functions."""

    @pytest.mark.parametrize('input_val,expected', [
        ('2024-01-15T00:00:00Z', '2024-01-15T00:00:00Z'),
        ('1705276800', '2024-01-15T00:00:00Z'),
        ('', None),
    ])
    def test_parse_date(self, input_val, expected):
        """Test date parsing with various formats."""
        from <IntegrationName> import parse_date
        result = parse_date(input_val)
        assert result == expected
```

## Test Data Directory

Create `test_data/` alongside the test file:
```
<IntegrationName>/
    <IntegrationName>.py
    <IntegrationName>_test.py
    test_data/
        command_one_response.json
        command_two_response.json
        error_response.json
```

Each JSON file contains a mock API response:
```json
{
    "id": "123",
    "name": "Test Object",
    "status": "active",
    "created": "2024-01-15T00:00:00Z"
}
```

## Key Testing Patterns

### Mocking demisto functions
```python
def test_fetch_incidents(mocker):
    """Test fetch-incidents command."""
    mocker.patch.object(demisto, 'params', return_value={
        'url': 'https://test.com',
        'apikey': {'password': 'test-key'},
        'first_fetch': '3 days',
        'max_fetch': '50',
    })
    mocker.patch.object(demisto, 'command', return_value='fetch-incidents')
    mocker.patch.object(demisto, 'getLastRun', return_value={})
    mocker.patch.object(demisto, 'setLastRun')
    mocker.patch.object(demisto, 'incidents')

    # Mock HTTP call
    mocker.patch('requests.Session.send', return_value=mock_response)

    from <IntegrationName> import main
    main()

    incidents = demisto.incidents.call_args[0][0]
    assert len(incidents) > 0
```

### Testing with requests_mock
```python
def test_with_requests_mock(requests_mock, client):
    requests_mock.get(
        'https://test.com/api/resource',
        json={'data': 'value'},
        status_code=200
    )
    result = client.get_resource()
    assert result['data'] == 'value'
```

### Testing error handling
```python
def test_api_error(requests_mock, client):
    requests_mock.get(
        'https://test.com/api/resource',
        json={'error': 'Not found'},
        status_code=404
    )
    with pytest.raises(DemistoException) as exc_info:
        client.get_resource()
    assert '404' in str(exc_info.value)
```

## Running Tests

```bash
# Via demisto-sdk (recommended - correct Docker environment)
demisto-sdk pre-commit -i Packs/<PackName>

# Direct pytest (needs CommonServerPython.py and demistomock.py in path)
cd Packs/<PackName>/Integrations/<IntName>/
PYTHONPATH=.:$PYTHONPATH pytest <IntName>_test.py -v

# With coverage
pytest <IntName>_test.py -v --cov=<IntName> --cov-report=term-missing
```
